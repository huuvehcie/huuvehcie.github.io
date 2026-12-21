# Технический отчёт: комплексное исследование Clouds.AppImage

**Артефакт:** Clouds.AppImage (https://update.clouds.org.ru/Clouds.AppImage)
**Дата исследования:** 21.12.2026
**Метод:** статический анализ (включая деобфускацию кода main-процесса и preload), инспекция упаковки и зависимостей, ограниченный динамический анализ в изолированной песочнице, внешняя верификация сведений

---

## 1. Резюме исследования

Исследован десктоп-клиент **Clouds 3.77.80.62535** для Linux (AppImage). Это брендированная сборка платформы корпоративных коммуникаций **eXpress** (разработчик Unlimited Technology LLC, homepage express.ms; подтверждено содержимым package.json — `author: Unlimited Technology LLC`, `appDesktopId: com.rtdc.clouds.desktop`, `homepage: https://express.ms`) под корпоративный заказчик «Clouds» (отдельный сервер обновлений update.clouds.org.ru и `dl.express.ms` с бакетом `tshd`).

Приложение построено на **Electron 39.8.10 / Chromium 142.0.7444.265** — актуальной, поддерживаемой линейке рантайма. Это полноценный клиент мессенджера: чаты, звонки (WebRTC), конференц-эффекты (виртуальный фон/шумоподавление на ONNX и OpenVINO), Smart Apps (мини-приложения в iframe через встроенный локальный прокси), удалённое управление рабочим столом, PDF-просмотр (PDFTron WebViewer), орфография (hunspell), Kerberos/OpenID-аутентификация.

**Полнота изучения.** Код main-процесса и preload был обфусцирован (javascript-obfuscator); в рамках исследования выполнена деобфускация 117 файлов (3480 подстановок строковых таблиц), после чего логика прочитана полностью. Рендерер (webpack-бандл ~19 МБ, обфусцированные имена) изучен выборочно — по ключевым строкам и потокам данных. Выполнены ограниченные динамические проверки: приложение запущено в изолированной среде (Xvfb), подтверждён работоспособный старт и подтверждён реальный дефект упаковки (см. ниже). Сценарии, требующие живого сервера и учётной записи (логин, звонки, Smart Apps, скачивание обновления), динамически не воспроизводились и помечены в матрице покрытия.

**Наиболее значимые выводы.**

1. **Подтверждённый дефект сборки Linux-версии (REL-01):** нативный модуль `robotjs.node` упакован внутрь `app.asar`, из которого `.node`-библиотеки не загружаются. Процесс удалённого управления падает при каждом старте (код 1), трижды перезапускается и отключается. Функция удалённой помощи в AppImage на Linux фактически неработоспособна, а каждый запуск сопровождается циклом падений.
2. **Избыточная привилегированность IPC (SEC-01, SEC-02):** рендерер имеет доступ к `read-file` (чтение произвольного файла с диска) и `robotApi.execute` (инъекция движений мыши и клавиатуры в любые приложения) без проверки контекста (например, активной сессии удалённой помощи). При компрометации рендерера (XSS, вредоносный Smart App) это даёт прямые примитивы чтения файлов и управления машиной.
3. **Ослабление заголовков для iframe-контента (SEC-03):** обработчик `onHeadersReceived` удаляет `X-Frame-Options` и заменяет CSP на `default-src * 'unsafe-inline' 'unsafe-eval' data: blob:` для всех ответов, кроме главного окна, плюс перезаписывает `Set-Cookie` на `SameSite=None`.
4. **Поставка неоправданно тяжёлая (PERF-01, CLEAN-01…03):** 726 МБ в распакованном виде; ~302 МБ — `node_modules` (651 пакет), из которых рантайму main-процесса нужно ~15 пакетов; 90 МБ — OpenVINO-модуль, загружаемый всегда; продублированы ONNX-рантаймы (2 копии по ~20 МБ) и включены нативные бинарники всех платформ (Windows/macOS) и тестовые файлы (`*.test.js`).
5. **Сильные стороны существенны:** современный рантайм, `contextIsolation` включён, `nodeIntegration` выключен, токены в системном keychain (keytar), Kerberos ограничен https+путём, локальный прокси — чистый CONNECT без MITM, отказоустойчивость продумана (watchdog, лимиты рестартов, crash screen, автоотключение GPU после сбоев), телеметрия по умолчанию отсутствует и включается сервером, crash-репорты не отправляются.

**Первоочередные действия:** P0 — исправить упаковку `robotjs.node` (asarUnpack) и закрыть произвольное `read-file`/`robotApi` гейтингом; P1 — сегментация preload-API по происхождению фреймов, ограничение URL обновлений и OpenID-окна allowlist'ом, обновление electron-updater/dompurify; P2 — сокращение поставки (node_modules, дубли ONNX, тестовые файлы); P3 — hardened AppRun/.desktop (sandbox), CSP для локального рендерера.

---

## 2. Общая информация и архитектура приложения

### 2.1. Идентификация артефакта

| Параметр | Значение |
|---|---|
| Имя | Clouds.AppImage |
| Размер | 271 770 082 байт (~259 МБ) |
| SHA-256 | `e27c36bf300bb2a5bd563fd8a4e655b6738cd7e817801ac14bca7579356883ef` |
| MD5 | `1ddbfda2712db0f36c2006f0349a88b0` |
| Формат | AppImage type 2 (squashfs, runtime `effcebc`), ELF x86-64 |
| Версия приложения | 3.77.80 (desktop-файл: X-AppImage-Version=3.77.80.62535) |
| Электронная подпись/update info | не встроены (`--appimage-signature` и `--appimage-updateinformation` пусты) |
| Обработчики схем | `expressapp://`, `exms://` (deep links мессенджера) |
| Категория (desktop) | Network;InstantMessaging;Chat |

Категория в desktop-файле и параметры соответствуют мессенджеру; подтверждено динамически: запуск формирует профиль `~/.config/Clouds`, лог-файл и окно клиента.

### 2.2. Технологический стек

- **Рантайм:** Electron 39.8.10, Chromium 142.0.7444.265, Node 22 (engines), V8. Линейка актуальна и поддерживается (по внешним данным Electron 39 соответствует Chromium 142 и поддерживается до апреля 2027).
- **Языки/сборка:** TypeScript/JS, webpack (рендерер: `build-electron/main.js` ~19 МБ + `vendor-main.js` ~6,6 МБ + воркеры: spellcheck 4,9 МБ, encryption 3,1 МБ, voiceRecord, timers и др.), electron-builder (AppImage). Main-процесс (1,9 МБ в 117 файлах) и preload минифицированы и обфусцированы javascript-obfuscator'ом (строковые таблицы).
- **Ключевые библиотеки (по package.json и node_modules):** React 18 + Redux Toolkit/redux-saga, slate (редактор), axios 1.13.4, dompurify 2.4.5, electron-updater 6.0.0, electron-log 4.4.8, keytar 7.9.0, libsodium-wrappers-sumo 0.7.11 (криптопримитивы, KDC-ключи), hunspell-asm, jszip, @sentry/browser 7.73.0, @yandex/smart-captcha, libphonenumber-js, PDFTron WebViewer (@frontend/pdftron-viewer), effects-sdk 3.5.6, @mediapipe/tasks-vision, ONNX Runtime (wasm), workbox (service worker в PDF-вьювере).
- **Нативные модули:** `TSVB.node` ≈87 МБ (Linux x64; по строкам — Intel OpenVINO inference engine; используется как ускоритель сегментации фона/шумоподавления в preload `inferer`), `robotjs.node` (6 платформенных вариантов, внутри asar), `keytar.node`, `WindowsShutdownHandler.node` (win), `crypt32-*.node` (win-ca), prebuilds `electron-clipboard-ex` (win/mac/linux).

### 2.3. Логическая архитектура

```
Clouds.AppImage (squashfs-root)
├── AppRun (bash) ──► clouds (Electron main, 191 МБ ELF)
├── resources/
│   ├── app.asar (276 МБ: electron/src (main+preload, обфусцировано),
│   │            build-electron (renderer-бандл, viewer PDFTron, html),
│   │            node_modules — 651 пакет, ~302 МБ)
│   ├── app.asar.unpacked (нативные модули: keytar, shutdown-handler, clipboard-ex, win-ca, jszip)
│   ├── app-update.yml (S3: endpoint https://dl.express.ms, bucket tshd, path desktop/3.77.80/Linux/)
│   ├── certs/custom-ca-bundle.pem («# Placeholder.»)
│   ├── libs/linux/TSVB.node (OpenVINO, ≈87 МБ)
│   ├── virtualBackground/ (42 МБ: ONNX wasm + модели + tsvb-web.js)
│   ├── noiseSuppression/ (36 МБ: ONNX wasm + модели + atsvb-web.js)
│   └── kerberos-config.json (whitelist: "")
├── usr/lib (libappindicator, libnotify, libgconf-2, libXss, libXtst, libindicator)
├── locales (55 языков, 44 МБ), chrome_crashpad_handler, chrome-sandbox (755, не setuid)
└── clouds.desktop (Exec=AppRun --no-sandbox %U)
```

**Процессы и подсистемы (main-процесс, деобфусцированный):**

- `main/index.js` — точка входа: single-instance lock, tray, автозапуск (auto-launch), deep links (`urlProtocol.js`), регистрация IPC (~50 каналов), powerMonitor, инициализация всех подсистем.
- `main/window.js` — главное окно: webPreferences `{contextIsolation: true, nodeIntegration: false, sandbox: false, nativeWindowOpen: true, spellcheck: true}`, загрузка `file://.../build-electron/index.html` (или `app://` при наличии `app-protocol-config.json` — в поставке отсутствует), восстановление после крэшей рендерера (до 3 перезагрузок, затем локальный crash screen `crash/crash.html`), watchdog «unresponsive» → `forcefullyCrashRenderer()`.
- `main/update.js` — electron-updater: авто-проверка раз в 6–12 ч, `autoDownload=false`, «patch»-обновления могут скачиваться тихо, на non-AppImage Linux — «link-обновление» (открыть URL .deb/.rpm).
- `main/smartAppProxy/` — подсистема Smart Apps: локальный HTTP-прокси (CONNECT-туннель) на 127.0.0.1 из диапазона портов, маршрутизация сессии через него (`session.setProxy`), upstream корпоративный прокси с Bearer/Cookie-аутентификацией, кастомный валидатор сертификатов (`setCertificateVerifyProc`, fail-closed), управление iframe-фреймами по именам (`webFrames.js`), автоматизация фреймов (`iframeCommands.js`: search_element/set_input_value/click_element/open_url).
- `main/remoteControl/` — удалённое управление: `utilityProcess.fork(proc.js)` + MessageChannelMain в рендерер, команды mouse/keyboard/drag через robotjs; координация дисплеев (`displaySources.js` — нумерация окон/экранов для шаринга).
- `main/auth/` — keytar-хранилище токенов (service «Clouds desktop»), Basic-auth с libsodium, OpenID-окно (`openid.js`), Kerberos Negotiate — только `https://` и путь `/api/v1/authentication/kerberos_suggests`, whitelist из конфига/аргументов `--kerberos-whitelist`.
- `main/certificates/` — custom CA (файл из `resources/certs`, активируется серверной конфигурацией `customCA.enabled`), системные CA (win-ca/mac-ca/файлы Linux), обработчик `certificate-error` с проверкой цепочки на custom CA.
- `main/performanceConfig.js` + `buildPerformanceDefaults.js` — конфиг `performance-config.json` в userData, флаги Chromium, автоотключение GPU после 3 крэшей GPU за 5 минут.
- `main/memoryCleaner.js` — периодическая очистка кэша и «жёсткая» перезагрузка окна при >1 ГБ памяти рендерера и простое пользователя ≥5 мин (флаги `memoryWatching`, `everydayDesktopReload` от сервера).
- `main/desktopLogs.js` — electron-log в файл (20 МБ ротация), опциональная CDP-диагностика (Network/Runtime/Security) по запросу из рендерера: тела запросов до 2 КБ, заголовки усекаются.
- `main/perfLog.js`, `diagnostics.js` — локальные метрики производительности (лог + IPC в рендерер, экспорт пользователю).

**Рендерер** — единое SPA (React/Redux) в локальном файле; общается с main через contextBridge-API (`web`, `dock`, `crashScreen`, `keychainDB`, `basicAuthDB`, `autoLaunch`, `desktopStreams`, `devTools`, `urlProtocol`, `editableExpressConfig`, `deviceMeta`, `performanceConfig`, `diagnostics`, `vdi`, `zoom`, `electronFs`, `robotApi`, `screenshot`, `iframeCommands`, `smartAppProxy`, `inferer` и др.) и с серверами напрямую (axios/WebSocket). Sentry инициализируется только при получении `sentryDSN` из серверной конфигурации.

**Хранение данных:** `~/.config/Clouds` (Chromium-профиль, Local Storage/IndexedDB/Cache), `logs/main.log`, `window-config.json`, `performance-config.json`, `express-config.json` (создаётся из аргументов/конфига), токены — в системном keychain через keytar (libsecret).

**Сетевые точки (из статического анализа):** сервер мессенджера (webClientUrl и API `/api/v1..v4/*` — messaging, phonebook, authentication, kdc, push), `dl.express.ms` (обновления, бакет `tshd`; анонимно отдаёт 403/404 — вероятно, доступ по подписанным URL/изнутри приложения), `update.clouds.org.ru` (дистрибутив), `xlnk.ms` (сервис ссылок), `effectssdk.ai` (сессии/статистика SDK эффектов), `storage.googleapis.com` (модель mediapipe face_landmarker), `fonts.gstatic.com` (шрифты в CSS), `api-maps.yandex.ru`/`geocode-maps.yandex.ru` (геокодер по серверному ключу), Sentry (при DSN).

---

## 3. Оценка полноты исследования (матрица покрытия)

| Направление | Статус | Методы | Что проверено | Что осталось непроверенным |
|---|---|---|---|---|
| Инвентаризация/упаковка | Выполнено | file, checksum, unsquashfs-экстракция, du, манифесты | Полная структура, размеры, конфиги, подписи AppImage | — |
| Реверс main+preload | Выполнено | Деобфускация (117 файлов), форматирование, полное чтение ключевых модулей | Вся логика main: IPC, окна, обновления, auth, прокси, remote control, сертификаты, логи | Второстепенные модули прочитаны выборочно (windowPosition, zoom, displaySources детально не документированы) |
| Рендерер | Частично | grep по обфусцированному бандлу, анализ потоков | Точки подключения, Sentry-гейтинг, эффекты, шаблоны API | Полный разбор 19 МБ бандла не выполнялся; точная карта Redux-состояния не восстанавливалась |
| Безопасность | Выполнено (статически), частично (динамически) | Аудит IPC-поверхности, webPreferences, заголовков, обновлений, auth, сертификатов | Все каналы IPC проанализированы; фактические атаки из iframe не воспроизводились | Динамическая проверка «preload в iframe удалённого Smart App», перехват трафика звонков |
| Приватность/телеметрия | Частично | Статический анализ потоков, grep внешних URL | Карта всех потенциальных потоков, гейтинг Sentry | Фактический сетевой трафик (эффекты, fonts, mediapipe) не снимался — нужны живые звонки/сессия |
| Производительность | Частично | Размерный анализ, динамический замер в песочнице (без GPU), анализ стартовых путей | Размер поставки, стартовая память, цикл падений remote control | Нет замеров на реальном железе с GPU; звонки/эффекты не нагружались |
| Надёжность | Частично | Анализ восстановительных механизмов + динамический запуск | Крэш-восстановление, watchdog, лимиты рестартов (по коду); подтверждён цикл падений robotjs | Долгие сессии, потеря сети,partial failures не воспроизводились |
| Чистота поставки | Выполнено | Полный перечень node_modules, поиск test-файлов, дубликатов, кросс-платформенных артефактов | 651 пакет, test-файлы, «index copy.js», дубли ONNX, чужеплатформенные бинарники | Точный список «мёртвых» пакетов (не тронутых webpack) требует сборочного окружения |
| Корректность функциональности | Частично | Чтение логики + запуск без сервера | Старт, окно, локализация, watchdog | Логин, обмен сообщениями, звонки — не воспроизводились (нужен сервер) |
| Совместимость | Частично | Анализ .desktop, usr/lib, флагов, платформенных ветвлений | Linux x64 AppImage проверен запуском | Windows/macOS-сборки в артефакте отсутствуют (только их артефакты в asar); Wayland-сессия не проверена |
| Эксплуатация/обновление | Частично | Анализ update.js/app-update.yml + внешние проверки endpoint'ов | Логика обновлений, доступность feed | E2E-установка обновления не выполнялась |

---

## 4. Общая оценка качества и сильные стороны

Технически продукт зрелый и проработанный; ниже — только подтверждённые анализом характеристики.

1. **Современный и поддерживаемый рантайм.** Electron 39.8.10 / Chromium 142 — свежая линейка с актуальными патчами Chromium; Node 22 в engines.
2. **Корректная базовая изоляция Electron.** `contextIsolation: true`, `nodeIntegration: false`, `nativeWindowOpen: true` на главном окне; вспомогательные окна (OpenID, рамки шаринга экрана) — с `sandbox: true` и `devTools: false`.
3. **Токены в системном хранилище.** Аутентификационные данные не лежат в JSON-файлах: keytar → libsecret/gnome-keyring (и аналоги на Win/macOS), операции постановлены в очередь (`authEnqueue`).
4. **Керberos без расширения поверхности.** Negotiate выполняется только к `https:` и строго к пути `/api/v1/authentication/kerberos_suggests`; whitelist передаётся через аргумент/конфиг.
5. **Локальный прокси без MITM.** `LocalProxy` — чистый CONNECT-туннель (для прямых хостов просто пересылает байты); TLS к upstream-прокси проверяет цепочку с учётом системных+кастомных CA; кастомный `CertificateValidator` fail-closed (неизвестный хост → REVOKED). Проверка custom-CA (`certificate-error`) тоже не открывает «всё подряд»: без активированной сервером конфигурации возвращает false.
6. **Продуманная отказоустойчивость main-процесса.** Восстановление рендерера после крашей с лимитами и локальным crash-screen; watchdog зависаний с `forcefullyCrashRenderer`; лимиты рестартов remote-control; автоотключение GPU-ускорения после повторных крэшей GPU; очистка кэша/перезагрузка окна при росте памяти с учётом активности пользователя и активных звонков.
7. **Консервативные обновления.** `autoDownload=false`, `autoInstallOnAppQuit=false` по умолчанию; diff-обновления отключены; на deb/rpm-Linux обновление через ссылку на пакет (пользователь ставит средствами системы); проверка версии приличным семантическим сравнением.
8. **Отсутствие обязательной телеметрии.** Crash-репорты (crashReporter/crashpad submitURL) не конфигурируются — не отправляются; Sentry включается только если сервер передал `sentryDSN`; логи — локальные файлы с ротацией; при включённой диагностике заголовки усекаются, тела ограничены 2 КБ/512 Б.
9. **Инструментированность.** Подробные perf-логи старта/GPU/системы (`[perf] system...`, `[perf] gpu...`), IPC-диагностика (process metrics, heap tracking), экспорт логов пользователем — эксплуатационная наблюдаемость выше среднего.
10. **Защита содержимого звонков.** `setContentProtection` для окна звонка и рамок шаринга; серверный флаг `isScreenshotDisabled` дополнительно включает защиту контента и блокирует копирование (`before-input-event`, контекстное меню).
11. **Обфускация клиентского кода** — затрудняет сторонний реверс и модификацию (для исследования потребовалась собственная деобфускация; это осознанное решение вендора).

---

## 5. Результаты комплексного технического аудита

Ниже — существенные проблемы. Классификация: [Д] подтверждённый дефект, [В] вероятный дефект, [Р] потенциальный риск, [А] архитектурный недостаток, [O] возможность оптимизации, [I] Informational.

### 5.1. Безопасность

**SEC-01 [Д, High] — IPC `read-file`: произвольное чтение файла из рендерера.**
- Локализация: `electron/src/main/index.js` (`ipcMain.handle('read-file')`), `electron/src/renderer/preload.js` (`contextBridge electronFs.readFile`).
- Суть: обработчик выполняет `fs.promises.readFile(путь)` без каких-либо ограничений на путь и возвращает буфер рендереру. Любой код в рендерере (в т.ч. потенциально скомпрометированный или удалённый Smart App, если preload доступен в iframe — см. ARC-01) может прочитать файлы, доступные пользователю ОС: SSH-ключи, файлы keyring-клиентов, документы.
- Первопричина: API создан для локального открытия вложений/файлов, но реализован без allowlist.
- Сценарий: XSS/вредоносный Smart App → `window.electronFs.readFile('/home/user/.ssh/id_rsa')` → отправка данных на внешний сервер.
- Рекомендация: ограничить чтение списком каталогов (userData, каталоги вложений, выбранные пользователем через диалог), либо перенести операцию в main с валидацией на стороне каждого вызова; для остальных случаев — explicit user intent (диалог).
- Проверка исправления: попытки чтения вне allowlist должны отклоняться; автотест на отрицательные пути (`..`, symlink) и позитивные сценарии вложений.

**SEC-02 [Д, High] — `robotApi.execute`/`execute-comand`: инъекция клавиатуры/мыши без гейта сессии.**
- Локализация: `preload.js` (`robotApi.execute`, `remote-control-port-request` отправляется безусловно при старте preload), `main/index.js` (`execute-comand`, `remote-control-port-request`), `main/remoteControl/proc.js`, `executor.js`.
- Суть: remote-control utility process запускается при каждом старте приложения и принимает команды `mouseMove/mouseClick/mouseScroll/drag*/typeText/keyTap/keyUp/keyDown`. Рендерер может отправлять команды в любой момент — main не проверяет, активна ли сессия удалённой помощи (флаг `isCallActive`/renderState в main не используется в этом пути). Порт (`MessageChannelMain`) выдаётся любому webContents, запросившему его.
- Сценарий: скомпрометированный рендерер (а также Smart App, если preload-API доступны в его iframe — см. ARC-01, требует динамического подтверждения п. 9.1) → `typeText` в сторонние окна ОС (например, терминал) — фактическое управление машиной.
- Рекомендация: гейт на main-стороне — команды принимаются только при подтверждённой активной remote-control сессии (событие от звонка, состояние в renderState), плюс валидация payload (координаты в пределах экрана, ограничение частоты), и отзыв портов при завершении сессии.
- Проверка: команды вне активной сессии должны отклоняться и логироваться; позитивный сценарий легитимной сессии — работает.

**SEC-03 [Д, Medium–High] — удаление `X-Frame-Options` и замена CSP для всех iframe-ответов.**
- Локализация: `main/webResourceCookies.js` → `resetResponseFrameHeaders()` (`session.onHeadersReceived`, регистрируется после загрузки приложения).
- Суть: для всех ответов, кроме главного окна: (1) удаляется `x-frame-options`; (2) `content-security-policy` заменяется на `default-src * 'unsafe-inline' 'unsafe-eval' data: blob:`; (3) `Set-Cookie` перезаписывается — удаляется `SameSite=Lax`, добавляется `SameSite=None; Secure` (Secure при этом сохраняется).
- Последствия: любой фрейм (Smart App, встроенные web-страницы, viewer) теряет встроенные CSP-защиты и клик-джекинг-защиты; cookies сторонних служб становятся отправляемыми в кросс-сайте. Это осознанный компромисс «чтобы Smart Apps грузились в iframe», но он применяется безусловно ко всему контенту, а не только к allowlist-хостам прокси.
- Рекомендация: применять понижение заголовков только к ответам проксируемых Smart App-хостов (список уже есть в `upstreamProxyAuthStore`), оставить CSP для остального; SameSite=None — только для хостов, которым это необходимо.
- Проверка: заголовки ответов не-проксируемых хостов должны сохранять исходные CSP/XFO; проксируемые — работать.

**SEC-04 [Д, Medium] — `sandbox: false` у главного окна.**
- Локализация: `main/window.js` (webPreferences), аналогично в override-опциях call-окна.
- Суть: preload требует Node (модули electron-log и пр.), поэтому sandbox выключен; в результате preload и его bridge выполняются в процессе с полным доступом к Node. Это усилитель последствий для SEC-01/SEC-02 и ARC-01.
- Рекомендация: перевод preload на sandbox-совместимую модель (contextBridge + ipcRenderer без require'ов тяжёлых модулей) поэтапно; хотя бы для окна звонка и detached-окон Smart Apps.
- Проверка: `process.sandboxed === true` в рендерере; функциональность preload сохранена.

**SEC-05 [Д, Medium] — desktop-запуск без Chromium sandbox.**
- Локализация: `clouds.desktop` (`Exec=AppRun --no-sandbox %U`), `chrome-sandbox` с правами 755 (не setuid).
- Суть: лаунчер всегда передаёт `--no-sandbox`; SUID-хелпер не установлен. В systemd-дистрибутивах без включённых user namespaces рендерер-процессы работают без chromium-песочницы. Компрометация рендерера облегчается.
- Первопричина: типичное ограничение AppImage (SUID внутри образа невозможен).
- Рекомендация: для AppImage — документировать требование `kernel.unprivileged_userns_clone`, использовать `--no-sandbox` только как fallback; в deb/rpm-пакетах устанавливать `chrome-sandbox` с 4755.
- Проверка: `ps` рендерер-процессов должен показывать `--enable-sandbox`/type=renderer с zygote-sandbox.

**SEC-06 [Д/Р, Medium] — URL фида обновлений контролируется рендерером; electron-updater 6.0.0 уязвим к CVE-2026-54673.**
- Локализация: `main/update.js` (`check-desktop-update` и `desktop-update-download` принимают `url` от рендерера и передают в `autoUpdater.setFeedURL` без allowlist), `package.json` (`electron-updater: 6.0.0`).
- Суть: (a) при компрометации рендерера можно подменить фид и дождаться «установки обновления» (AppImage-установка — это замена файла; проверка целостности — sha512 из того же подменённого фида); (b) независимо от (a), версия 6.0.0 входит в диапазон CVE-2026-54673 (electron-updater < 9.7.0: заголовок авторизации типа `PRIVATE-TOKEN` пересылается при кросс-доменных редиректах; CVSS 8.2). Для S3-провайдера с server-side подписанными URL применимость (b) ограничена, но зависимость стоит обновить.
- Рекомендация: restrict фид — сравнение с origin `app-update.yml`/серверным `desktopUpdateUrl` (allowlist хостов); обновить electron-updater до ≥9.7.0 (или актуальной ветки 6.x с бэкпортом, если доступна).
- Проверка: попытка установки фида на посторонний хост должна отклоняться; e2e-обновление с легитимного фида работает.

**SEC-07 [Д, Medium] — OpenID-окно открывает произвольный URL, success определяется подстрокой.**
- Локализация: `main/auth/index.js` (`auth-openid-redirect` → `showOpenIdWindow(url)` без валидации), `main/openid.js` (`did-navigate` → `includes('api/v1/ad_integration/openid/success')`).
- Суть: рендерер может открыть любое окно с произвольным URL (фишинг под окно входа); сигнал «успех» отдаётся рендереру при любой навигации, содержащей подстроку — подделка на URL-параметре/фрагменте возможна.
- Рекомендация: валидировать origin OpenID-провайдера (allowlist из серверной конфигурации), проверять `new URL(...).origin` и полный путь для success.
- Проверка: навигации на посторонние домены — блокируются/логируются; success только для точного URL.

**SEC-08 [В, Low–Medium] — dompurify 2.4.5: CVE-2024-47875 (nesting-based mXSS; исправлено в 2.5.0/3.1.3).**
- Локализация: `node_modules/dompurify/package.json` (версия 2.4.5).
- Суть/оговорка: пакет установлен, но прямые строки `DOMPurify/sanitize` в desktop-бандле не найдены — фактическое использование в desktop-сборке не подтверждено (возможно, используется в общей web-кодовой базе или затриевлся). Если санитизация пользовательского HTML в рендерере выполняется этим пакетом — уязвимость мXSS применима к контенту сообщений.
- Рекомендация: обновить до ≥2.5.0 (или 3.x) независимо от подтверждения использования; трассировать использование при сборке.
- Проверка: `npm ls dompurify`/webpack-статистика; регресс-тесты на mXSS-наборах.

**SEC-09 [Р, Low] — устаревшие/неподдерживаемые зависимости.** keytar 7.9.0 (архивирован/не поддерживается), electron-log 4.4.8 (текущая 5.x), @sentry/browser 7.73.0 (8.x), dompurify 2.x (3.x), `libsodium-wrappers-sumo` (крупный «сумо»-бандл вместо针对性 сборок). Рекомендация: план ротации (keytar → безопасное хранилище через Electron safeStorage, который к тому же не требует внешних нативных сборок).

**SEC-10 [Д, Low] — маскирование заголовков в диагностических логах — только усечение.**
- Локализация: `main/desktopLogs.js` (`maskHeaderValue`: заголовки длиннее 80 символов сохраняют первую половину).
- Суть: `Authorization: Bearer …` типично >80 символов — в лог уходит префикс токена (до ~40 символов), что не полноценная маска. Тела ограничены, но метаданные запросов (URL, полные короткие заголовки) пишутся полностью.
- Рекомендация: замен усечения на удаление/редакцию чувствительных имён заголовков (authorization, cookie, proxy-authorization, private-token).

**SEC-11 [I] — `ELECTRON_DISABLE_SECURITY_WARNINGS = "false"`.**
- `main/index.js::initApp` присваивает строку `"false"` — этим предупреждения Electron не отключаются (отключение — `"true"`). Мёртвая/ошибочная строка; фактического вреда нет, но вводит в заблуждение.

### 5.2. Корректность и надёжность

**REL-01 [Д, High] — remote control не работает в packaged AppImage (упаковка robotjs).**
- Локализация: `electron/src/main/remoteControl/robotjs/index.js` (`require('./electron-linux-x64/robotjs.node')`), конфигурация electron-builder (asarUnpack не включает robotjs).
- Доказательство (динамическое): в изолированном запуске utility-процесс логирует `Loading RobotJS from: ./electron-linux-x64/robotjs.node` и завершается кодом 1 (`MODULE_NOT_FOUND`: `.node` внутри asar не может быть dlopen'нут); main трижды перезапускает процесс и фиксирует «restart limit reached». Повторяется при каждом старте.
- Последствия: функция удалённой помощи (управление ПК собеседником) в AppImage недоступна; каждый старт тратит время и память на 4 бесполезных запуска процесса.
- Рекомендация: вынести `robotjs/**` в `asarUnpack` (аналогично keytar) и/или перейти на динамическую загрузку по `process.resourcesPath`.
- Проверка: в packaged-сборке utility-процесс стартует без ошибок; лог «Loading RobotJS» без последующего exit; smoke-тест управления.

**REL-02 [Д, Low] — обработчик `will-download` применяется только на Windows** (`process.platform !== 'win32' → return`). На Linux/macOS фильтры диалога сохранения не настраиваются — поведение по умолчанию Chromium (работает, но UX непоследователен).

**REL-03 [В, Low] — `windowPosition`/`zoom` и другие подсистемы читают/пишут файлы userData без бакапа** — при повреждении JSON возможны ошибки старта; часть операций защищена try/catch (подтверждено для performance-config), для window-config.json защита не проверялась.

### 5.3. Архитектура

**ARC-01 [А, Medium] — единый привилегированный preload для всех фреймов.**
- Суть: preload с полным набором bridge-API (robotApi, electronFs, keychainDB, smartAppProxy, devTools и др.) назначается окну; в Electron preload исполняется и в дочерних iframe. Удалённый контент Smart Apps, загруженный в iframe главного окна, потенциально получает те же API (динамически не воспроизведено — нет живого Smart App; помечено как архитектурный риск, требующий проверки).
- Рекомендация: сегментировать API по origin: для proxied/remote-фреймов — минимальный набор (например, только `smartAppProxy`-события), привилегированные API — только для главного фрейма локального origin (`process.parentPort`/проверка `webFrame`/`location.ancestorOrigins` + отдельный preload по сессии/окну).

**ARC-02 [А, Low] — смешение ответственности main-процесса.** IPC-поверхность (~50 каналов) регистрируется разрозненно; часть хендлеров без валидации аргументов (см. SEC-01/02/07). Рекомендация: единый слой IPC с валидацией входа и политиками (allowlist origin/состояния) — снизит класс ошибок при развитии.

### 5.4. Приватность и потоки данных (кратко; детали — раздел 7)

**PRIV-01 [Р, Medium]** — Sentry по DSN от сервера, `initialScope.user.id` — включается серверной конфигурацией. **PRIV-02 [Р, Medium]** — эффекты звонков: `effectssdk.ai` (session/stats) и `storage.googleapis.com` (модель mediapipe) — когда именно инициируются запросы (при старте звонка/включении эффекта) динамически не подтверждено. **PRIV-03 [I]** — геокодер Яндекса с серверным ключом и подстановкой Referer. **PRIV-04 [Д, Low]** — локальный прокси пишет host:port CONNECT-запросов в main.log. **PRIV-05 [Д, Low]** — `deviceMeta` exposes hostname/networkInterfaces/systemInfo в рендерер (диагностика/контакт-центр сценарии; оттуда может отправляться на сервер).

---

## 6. Производительность и потенциал оптимизации

**Подтверждено (размер/старт):**
- Полный размер распакованного образа — **726 МБ** (AppImage 259 МБ). Основные статьи: `clouds` (Electron runtime) 191 МБ; `app.asar` 276 МБ (из них `node_modules` ~302 МБ в распакованном виде, build-electron ~90 МБ с PDFTron-viewer 44 МБ); `TSVB.node` ≈87 МБ; virtualBackground 42 МБ; noiseSuppression 36 МБ; locales 44 МБ (55 языков).
- Стартовое потребление в песочнице (2 vCPU, 4 ГБ, software rendering — GPU недоступен, поэтому цифры **индикативные**, не бенчмарк): main ~261 МБ RSS + рендерер до ~280 МБ RSS в первый минуту (лог perf: rendererMemMb 100→279), 3+ дочерних процесса по ~50–70 МБ. На реальном железе с GPU значения будут ниже; абсолютные выводы не делаются.

**Подтверждённые/статические неэффективности:**
- **PERF-01 [O, Medium]:** в `app.asar` поставляется полный `node_modules` (651 пакет, ~302 МБ), тогда как рантайму main/preload требуется ~15 пакетов (electron-log, electron-updater, keytar, auto-launch, ini, dayjs, mime-types, mac-ca, win-ca, libsodium-wrappers-sumo, node-machine-id, @frontend/*, electron-context-menu и пр.) — рендерер инлайнится webpack'ом (подтверждено: ссылки на `node_modules/...` в бандле только build-time; словари орфографии вкомпилированы в spellCheckWorker). Вынос неиспользуемых пакетов из asar уменьшит размер и поверхность атаки.
- **PERF-02 [O, Medium]:** `requireTSVB()` в preload выполняется всегда при загрузке (dlopen ≈87 МБ OpenVINO-модуля), независимо от того, будет ли использован виртуальный фон. Загрузка по требованию (при включении эффекта) сократит стартовую память/время.
- **PERF-03 [O, Low]:** дубли ONNX-рантаймов: `ort-wasm.wasm` (9,7 МБ) и `ort-wasm-simd.wasm` (10,6 МБ) лежат в обоих каталогах (noiseSuppression и virtualBackground) — суммарно ~40 МБ против ~20 МБ при общем каталоге; плюс `ort-wasm-simd.jsep.wasm` 17,4 МБ. Модели `model-5.5.0.tsvb` и `m-model-5.5.0.tsvb` сосуществуют.
- **PERF-04 [O, Low]:** 55 локалей Chromium (44 МБ) — для корпоративного клиента можно ограничить списком поддерживаемых языков UI (ru/en и др.).
- **PERF-05 [O, Low]:** кросс-платформенные нативные артефакты внутри asar (robotjs ×6 платформ, clipboard-ex prebuilds ×5, win-ca, WindowsShutdownHandler) — мертвый груз для конкретной платформенной сборки.

**План измерений (обязателен до выводов о скорости):**
1. Холодный/тёплый старт на эталонном железе (GPU on): тайминги по уже существующим perf-маркерам (`web-app-loaded`, `STARTUP_*`), метрики: time-to-first-paint, RSS по процессам, число форков.
2. Профиль стартового пути preload (после PERF-02): сравнение времени `dlopen` TSVB.node.
3. Размер/память при звонке с виртуальным фоном (OpenVINO vs ONNX-wasm путь), CPU% на слабых машинах (`isWeakComputer`: <4 ГБ RAM или ≤4 ядра <2,5 ГГц).
4. Долгая сессия (8 ч) с memoryCleaner: частота hardReload, память до/после.

---

## 7. Приватность, телеметрия и потоки данных

Отдельно зафиксированы все существенные потоки; статус: [П] подтверждено передачей динамически, [С] следует из реализации статически, [Н] требует динамической проверки.

| # | Поток | Источник → Получатель | Условия | Статус | Отключение |
|---|---|---|---|---|---|
| 1 | Трафик мессенджера (сообщения, звонки, API) | Клиент → сервер организации (webClientUrl) | Основная работа | С/Н | Нет (это назначение продукта) |
| 2 | Проверка/скачивание обновлений | Клиент → `desktopUpdateUrl`/`dl.express.ms` | Раз в 6–12 ч + вручную; авто-скачивание только patch | С | Флаг `updateEnabled=false` в серверной конфигурации |
| 3 | Sentry (ошибки) | Клиент → DSN из `sentryDSN` | Только если сервер передал DSN | С | Не передавать DSN сервером |
| 4 | Эффекты звонков: сессии/статистика SDK | Клиент → `effectssdk.ai` (`/sdk/session/`, `/sdk/stats/`) | При использовании эффектов (точный момент не подтверждён) | Н | Не включать эффекты; конфигурация SDK сервером |
| 5 | Модель face_landmarker | Клиент → `storage.googleapis.com` | При инициализации mediapipe (условия не подтверждены) | Н | Не включать соответствующие эффекты |
| 6 | Геокодер | Клиент → `api-maps.yandex.ru`, `geocode-maps.yandex.ru` (с серверным ключом, Referer подменяется на webClientUrl) | При работе с картами/геолокацией в клиенте | С | Отключить карты серверной конфигурацией (`mapsProvider`) |
| 7 | Шрифты Google Fonts | Клиент → `fonts.gstatic.com` | Зашиты в CSS бандла; есть и локальные шрифты (inter.ttf) — фактический сетевой запрос требует проверки | Н | Заменить на локальные шрифты |
| 8 | Ссылки | Клиент → `xlnk.ms` | Раскрытие коротких ссылок/превью | С | Зависит от настроек превью |
| 9 | Логи CONNECT прокси (host:port Smart Apps) | Клиент → файл main.log | При работе Smart Apps | П | — (локальный файл) |
| 10 | Диагностические логи CDP (URL, тела ≤2 КБ, заголовки усечённые) | Рендерер → main → файл/экспорт пользователем | Только при включении пользователем | С | Не включать диагностику |

Ключевые выводы: **телеметрия по умолчанию отсутствует** (crash-репорты не настроены, Sentry сервер-зависимый, метрики локальные). Потоки 4–7 — третьи стороны (Google/Yandex/Effects SDK) — корпоративному заказчику с требованиями о локализации трафика стоит зафиксировать их поведение динамически (раздел 9) и при необходимости исключить серверной конфигурацией. `ELECTRON_DISABLE_SECURITY_WARNINGS` и cookie-перезаписи (SEC-03) на телеметрию не влияют.

---

## 8. Чистота программного продукта и кодовой базы

**CLEAN-01 [Д]:** в production-поставку включены тестовые файлы: `desktopLogs.test.js`, `perfLog.test.js`, `commandLineFeatures.test.js`, `platform.test.js`, `localProxy.test.js`, `mouse.test.js`, `cursor.test.js`, `coordinates.test.js`, `badgeGenerator.test.js` — в asar. Рисков безопасности не несёт (не исполняются), но увеличивает размер и выдаёт внутреннюю структуру.

**CLEAN-02 [Д]:** мусорный файл разработки `main/remoteControl/windowsManager/index copy.js` в поставке.

**CLEAN-03 [Д]:** кросс-платформенные нативные артефакты: robotjs для win/darwin/linux×x64/arm64 (6 шт.), prebuilds clipboard-ex (darwin-arm64/x64, win32-ia32/x64), `WindowsShutdownHandler.node`, `crypt32-ia32.node` — в Linux-сборке не используются. Аналогично `libs/win`, `libs/mac` отсутствуют (TSVB поставлен только для Linux — корректно), но preload ожидает их на других ОС — т.е. это Linux-специфичная сборка, содержащая чужеплатформенные модули.

**CLEAN-04 [Д]:** ~640 из 651 пакета node_modules не требуются рантайму (см. PERF-01). Кандидаты на исключение из dependencies при чистке манифеста: `workbox-*` (используются в web/PDF-вьювере сборки), `google-map-react` (строки gmapsApiKey есть, но бандл-использование не подтверждено), `dictionary-en/en-us/ru` (вкомпилированы в worker), `@redux-saga/testing-utils`, `attr-accept` (7,2 МБ — транзитивный балласт react-dropzone), `core-js`+`core-js-pure` (30 МБ оба варианта).

**CLEAN-05 [Д]:** мёртвый код AppRun: блок EULA (`isEulaAccepted=1` всегда — диалог никогда не показывается), `DEBUG`-ветка с `env`-дампом (потенциально пишет окружение в stdout при `DEBUG=1` — документировать), относительный `XDG_DATA_DIRS="./share/:..."` (не соответствует схеме остальных экспортов, использующих `$APPDIR`).

**CLEAN-06 [Д]:** файлы-заглушки: `resources/certs/custom-ca-bundle.pem` = `# Placeholder.` (и корректно: CA по умолчанию неактивен), `kerberos-config.json` `whitelist: ""`. Оставлять можно, но они вводят в заблуждение при аудите.

**CLEAN-07 [Д]:** локали `unsupported-browser.html` + иконки браузеров (chrome/firefox/opera/yandex) в build-electron/html — вероятно, артефакт web-версии; в desktop не используется (не подтверждено ссылками).

**CLEAN-08 [I]:** `LICENSES.chromium.html`, `LICENSE.electron.txt`, лицензии в node_modules — обязательные атрибуты поставки; не трогать. Лицензия продукта — проприетарная «Express-1.0», PDFTron/effects-sdk — коммерческие (лицензионные файлы в поставке отсутствуют — проверить compliance-процедуру вендора).

**Риски удаления и проверки:** исключения из node_modules валидировать сборкой (webpack-статистика + smoke-запуск), robotjs/TSVB не трогать без учёта REL-01/PERF-02, тестовые файлы удалять из asar, но сохранять в репозитории.

---

## 9. Предложения по дальнейшему выявлению дефектов

1. **IPC из iframe Smart App (ARC-01/SEC-01/02):** в изолированной среде с тестовым сервером открыть Smart App в iframe и проверить доступность `window.robotApi`, `window.electronFs`, `window.keychainDB` из фрейма чужого origin. Ожидаемый результат: полный доступ (тогда риск подтверждается) или отсутствие (тогда механизм изоляции фреймов существует и задокументировать его). Это ключевой тест, определяющий критичность SEC-01/02.
2. **Сетевой захват при звонке с эффектами:** mitmproxy/журнал DNS — подтвердить/опровергнуть потоки 4–7 (effectssdk.ai, googleapis, gstatic) и их триггеры (старт звонка vs включение эффекта). Результат: точная матрица внешних потоков для раздела приватности.
3. **E2E-обновление:** с сервером — проверить полный цикл `latest.yml` → скачивание → установка AppImage, поведение при подмене подписи/файла (sha512 mismatch), редиректы (актуально для CVE-2026-54673).
4. **Трассировка использования dompurify:** webpack-bundle-analyzer/исходники сборки — подтвердить, санитизируется ли HTML сообщений (SEC-08), и чем именно (если не dompurify — каким механизмом).
5. **Wayland-сессия:** запуск под Wayland (флаг `isWayland` учтён в коде) — проверка шаринга экрана, setContentProtection, tray.
6. **Нагрузочные/долгие сессии:** 8-часовая сессия с звонками — проверить memoryCleaner (hardReload при 1 ГБ), рост памяти рендерера, поведение IndexedDB.
7. **Обход allowlist Kerberos:** проверка, что `--kerberos-whitelist` не позволяет перенаправить Negotiate-креды на чужой хост (аргумент командной строки пользователь контролирует — оценить последствия).
8. **Fuzzing deep links:** `expressapp://`/`exms://` URL с некорректными payload'ами (regex в `openChat`, smartapp-link-init) — проверка устойчивости парсинга.
9. **Проверка `customCA`-конфигурации сервером:** поведение при валидном, но просроченном сертификате корпоративного CA (валидатор не проверяет сроки/SAN — см. 5.1, потенциальный обход при компрометации CA-ключа).

---

## 10. Ограничения и непроверенные области

**Выполнено фактически:** полный статический разбор main-процесса и preload после деобфускации; инспекция всей упаковки и конфигураций; карта IPC-поверхности и внешних эндпоинтов; динамический запуск в изолированной среде (Xvfb) с подтверждением старта и REL-01; размерный анализ; внешняя верификация версий/CVE.

**Ограничения среды:** нет root (нельзя установить SUID chrome-sandbox, dbus), нет живого сервера Clouds/учётной записи — не воспроизведены логин, чаты, звонки, Smart Apps, обновление; GPU в песочнице отсутствует (software rendering) — метрики памяти/CPU индикативны, не бенчмарк; нет Windows/macOS-артефактов в поставке (только их внутренние модули) — кроссплатформенные выводы ограничены Linux.

**Непроверенные области (осознанно):** полный разбор рендерер-бандла 19 МБ; фактические сетевые потоки звонков; поведение preload в iframe (ARC-01); e2e-обновление; long-run стабильность; Wayland.

**Дополнительные материалы, которые улучшили бы результат:** доступ к тестовому инстансу сервера (или тестовая учётная запись), исходный код без обфускации (вендорский internal), SBOM/состав сборки от вендора, deb/rpm-варианты сборки для сравнения упаковки.

---

## 11. Приоритетный план улучшения приложения

**P0 — немедленно**
1. **REL-01:** вынести robotjs (и проверить перечень asarUnpack) — восстановить remote control в AppImage. (SEC не влияет, но ломает заявленную функцию и штатный старт.)
2. **SEC-01:** ограничить `read-file` (allowlist каталогов/диалог).
3. **SEC-02:** гейт `robotApi`/`execute-comand` по активной remote-control сессии + валидация команд.

**P1 — высокий**
4. **SEC-06:** allowlist для URL обновлений; обновление electron-updater ≥9.7.0 (CVE-2026-54673).
5. **ARC-01:** сегментация preload-API по origin фреймов (проверка из п.9.1 → фикс).
6. **SEC-03:** применять понижение заголовков только к Smart App-хостам.
7. **SEC-07:** origin-валидация OpenID-окна и success-URL.
8. **SEC-08:** dompurify → ≥2.5.0 (лучше 3.x).

**P2 — средний**
9. **PERF-01/03/05 + CLEAN-01/02/03/04:** чистка поставки (node_modules из asar, дубли ONNX, тестовые файлы, `index copy.js`, чужеплатформенные бинарники) — цели: −250…−300 МБ распакованных, меньше поверхность атаки.
10. **PERF-02:** ленивая загрузка TSVB.node.
11. **SEC-04/SEC-05:** план перевода preload на sandbox; для deb/rpm — setuid chrome-sandbox; для AppImage — документирование userns.
12. **SEC-10:** маскирование чувствительных заголовков в диагностике.

**P3 — последующие**
13. **SEC-09/ARC-02:** ротация keytar → Electron safeStorage, electron-log 5.x, единый IPC-слой с валидацией.
14. **PERF-04:** сокращение локалей.
15. **CLEAN-05:** чистка AppRun (EULA-блок, XDG_DATA_DIRS), CSP для локального рендерера, `ELECTRON_DISABLE_SECURITY_WARNINGS` убрать/исправить (SEC-11).

---

## 12. ЗАДАНИЕ АГЕНТУ-РАЗРАБОТЧИКУ НА ИСПРАВЛЕНИЕ И УЛУЧШЕНИЕ ПРИЛОЖЕНИЯ

### 12.1. P0-1: Восстановить работу remote control в packaged AppImage (REL-01)
- **Компоненты:** конфигурация сборки (electron-builder, раздел asarUnpack), `electron/src/main/remoteControl/robotjs/index.js`.
- **Целевое поведение:** в собранном AppImage utility-процесс remote control стартует без ошибок и остаётся живым; функция управления доступна в звонке.
- **Требуемые изменения:** гарантировать, что каталог `electron/src/main/remoteControl/robotjs/**` (нативные `.node` для всех платформ или только текущей) распаковывается из asar в реальную файловую систему; загрузка модуля должна резолвиться по реальному пути (не внутри asar). Устранить первопричину (упаковку), а не симптом (обход загрузки).
- **Сохранение функциональности:** dev-режим (`NODE_ENV=development`) продолжает работать; поведение на Windows/macOS не изменяется.
- **Критерии приёмки:** в AppImage-сборке: старт без сообщений `[RemoteControl] process gone`; лог содержит успешную загрузку robotjs; smoke-тест команды `mouseMove` в изолированной среде выполняется; в main.log отсутствуют «restart limit reached».
- **Регрессии:** проверка deb/rpm-сборок (если применимо), проверка старта на чистой машине без devel-зависимостей.

### 12.2. P0-2: Ограничить IPC `read-file` (SEC-01)
- **Компоненты:** `main/index.js` (хендлер `read-file`), `renderer/preload.js` (`electronFs.readFile`), вызывающий код рендерера.
- **Целевое поведение:** чтение возможно только для файлов в явно разрешённых контекстах (каталоги вложений приложения, userData, файлы, выбранные пользователем системным диалогом); запросы вне allowlist отклоняются с логированием.
- **Требуемые изменения:** серверная валидация пути на main-стороне (нормализация, запрет `..`, symlink-трассировка), исключить передачу произвольных путей из рендерера; если API использовался для открытия вложений — сопоставить с фактическим каталогом загрузок приложения.
- **Критерии приёмки:** попытка чтения `/etc/passwd`, `~/.ssh/*`, произвольных путей возвращает ошибку; легитимные сценарии (вложения, аватары, словари) работают; тесты на traversal и symlink.
- **Регрессии:** полный ручной прогон сценариев с файлами (отправка, сохранение, печать PDF).

### 12.3. P0-3: Гейтинг remote-control команд (SEC-02)
- **Компоненты:** `main/index.js`, `main/renderState` (состояние сессии), `remoteControl/proc.js`, `executor.js`, `renderer/preload.js`.
- **Целевое поведение:** команды управления принимаются только при активной сессии удалённой помощи, подтверждённой звонком; вне сессии — отклоняются; порт MessageChannel выдаётся только активному окну звонка; payload валидируется (тип команды, координаты в пределах дисплея, rate limit).
- **Критерии приёмки:** команды из рендерера без активной сессии отклоняются (юнит- и e2e-тесты); легитимный сценарий удалённой помощи не нарушен; координаты вне экрана отбрасываются.
- **Регрессии:** полный сценарий звонка с передачей управления и без неё.

### 12.4. P1-1: Allowlist URL обновлений + обновление electron-updater (SEC-06)
- **Компоненты:** `main/update.js`, зависимости (electron-updater).
- **Целевое поведение:** `setFeedURL` принимает только URL с хостом, совпадающим с базовым из `app-update.yml`/серверной конфигурации; electron-updater обновлён до версии ≥9.7.0 (CVE-2026-54673) либо иной версии с бэкпортом.
- **Критерии приёмки:** рендерер не может установить фид на посторонний хост (отклонение + лог); e2e-обновление с легитимного фида успешно; `npm audit`/SBOM не показывает CVE-2026-54673.
- **Регрессии:** сценарии «link-обновление» на deb/rpm-Linux, «тихие» patch-обновления.

### 12.5. P1-2: Сегментация preload-API по происхождению (ARC-01)
- **Компоненты:** `renderer/preload.js`, `main/window.js`, подсистема Smart Apps.
- **Целевое поведение:** привилегированные API (`robotApi`, `electronFs`, `keychainDB`, `devTools`, `smartAppProxy`, `editableExpressConfig` и др.) доступны только фреймам локального origin приложения; фреймы удалённых Smart Apps получают минимально необходимый интерфейс (или ничего, если взаимодействие идёт через iframeCommands с main-стороны).
- **Требуемые изменения:** разделение preload-логики по фреймам/сессиям; явная проверка origin перед expose (или раздельные preload для окон Smart Apps).
- **Критерии приёмки:** из iframe стороннего хоста `window.robotApi`, `window.electronFs`, `window.keychainDB` отсутствуют; функциональность Smart Apps сохраняется.
- **Регрессии:** набор корпоративных Smart Apps, звонковое окно, detached-окна.

### 12.6. P1-3: Заголовки ответов — только для Smart App-хостов (SEC-03)
- **Компоненты:** `main/webResourceCookies.js`.
- **Целевое поведение:** удаление XFO/CSP и перезапись SameSite применяются только к ответам хостов, фактически проксируемых для Smart Apps; остальной контент сохраняет серверные заголовки.
- **Критерии приёмки:** ответ не-проксируемого хоста содержит исходные CSP/XFO; Smart Apps продолжают открываться; e2e-тесты на набор встроенных страниц.
- **Регрессии:** все сценарии с iframe (Smart Apps, PDF-viewer, webview-страницы).

### 12.7. P1-4: OpenID-origin валидация (SEC-07)
- **Критерии приёмки:** окно OpenID открывается только на origin из серверной конфигурации; success-сигнал — только при точном совпадении пути; попытки фишинг-навигации блокируются и логируются.

### 12.8. P1-5: Обновление dompurify ≥2.5.0 (SEC-08) и фиксация использования санитизации
- **Критерии приёмки:** версия в lock-файле ≥2.5.0; подтверждён (bundle-analyzer'ом/тестами) путь санитизации HTML сообщений; регресс-тесты на mXSS-наборах проходят.

### 12.9. P2: Чистка поставки (PERF-01/03/05, CLEAN-01/02/03/04)
- **Целевое поведение:** из asar исключены не требующиеся рантайму пакеты; ONNX-wasm общий; тестовые файлы и `index copy.js` удалены из поставки; кроссплатформенные нативные модули ограничены целевой платформой.
- **Требуемые изменения:** список исключений в конфигурации сборки (не редактировать постфактум asar); гарантия через сборочный pipeline.
- **Критерии приёмки:** размер AppImage снижен (цель −100…150 МБ сжатых); smoke-запуск + полный ручной регресс (чаты/звонки/файлы/орфография); отсутствие `*.test.js` в asar.
- **Ограничение:** robotjs/TSVB/модели не трогать вне задач 12.1/12.10.

### 12.10. P2: Ленивая загрузка TSVB (PERF-02)
- **Критерии приёмки:** `dlopen` TSVB.node выполняется при первом обращении к виртуальному фону/шумоподавлению; старт без эффектов не загружает модуль (замер RSS/time); эффекты работают.

### 12.11. P2/P3: Прочее
- Маскирование Authorization/Cookie/Proxy-Authorization/Private-Token в `desktopLogs.js` (SEC-10).
- План перевода preload на `sandbox: true` (SEC-04) — поэтапно, начиная с окна звонка и detached-окон.
- Для deb/rpm-сборок — установка `chrome-sandbox` 4755; AppImage — документирование user namespaces (SEC-05).
- AppRun: удалить мёртвый EULA-блок и `env`-дамп, исправить `XDG_DATA_DIRS` на `$APPDIR`-относительный (CLEAN-05); убрать `ELECTRON_DISABLE_SECURITY_WARNINGS` (SEC-11).
- Добавить CSP meta для локального рендерера (изолированный file://-контент).
- keytar → Electron safeStorage (SEC-09) — отдельная задача с миграцией данных пользователей.

### 12.12. Общие требования к исправлениям
- Сохранять публичные форматы хранения (userData, keychain-ключи) и совместимость профилей; не ломать deep links и серверные конфигурации (`express-config.json`, AppConfig.ini).
- Все изменения — через исходники и конфигурацию сборки; ручная модификация готового asar запрещена.
- Для каждого пункта — юнит-тесты (где применимо) и ручной регресс-чеклист; сборка Linux AppImage + deb/rpm для верификации.
- Гипотезы (ARC-01 без подтверждения из п. 9.1, SEC-08 без подтверждения использования) в обязательные исправления включать только после подтверждения трассировкой.

---

## Приложение A. Идентификаторы проблем

| ID | Критичность | Классификация | Краткое описание |
|---|---|---|---|
| SEC-01 | High | Подтверждённый дефект | IPC read-file — произвольное чтение файлов |
| SEC-02 | High | Подтверждённый дефект | robotApi/execute-comand без гейта сессии |
| SEC-03 | Medium–High | Подтверждённый дефект | Удаление XFO/замена CSP/SameSite для всех iframe |
| SEC-04 | Medium | Подтверждённый дефект | sandbox:false главного окна |
| SEC-05 | Medium | Подтверждённый дефект | --no-sandbox в desktop-запуске |
| SEC-06 | Medium | Дефект+Риск | URL обновлений из рендерера; electron-updater CVE-2026-54673 |
| SEC-07 | Medium | Подтверждённый дефект | OpenID-окно произвольный URL, success по подстроке |
| SEC-08 | Low–Medium | Вероятный дефект | dompurify 2.4.5 (CVE-2024-47875) |
| SEC-09 | Low | Риск | keytar/electron-log/sentry устаревшие |
| SEC-10 | Low | Подтверждённый дефект | Маскирование заголовков = усечение |
| SEC-11 | Informational | Informational | ELECTRON_DISABLE_SECURITY_WARNINGS="false" |
| REL-01 | High | Подтверждённый дефект | robotjs в asar → remote control неработоспособен |
| REL-02 | Low | Подтверждённый дефект | will-download только win32 |
| ARC-01 | Medium | Архитектурный недостаток | Единый привилегированный preload для всех фреймов |
| ARC-02 | Low | Архитектурный недостаток | Разрозненная IPC-поверхность без валидации |
| PRIV-01..05 | Medium/Info | Риск/Informational | Sentry по DSN, effectssdk.ai, mediapipe, логи прокси, deviceMeta |
| PERF-01..05 | Medium/Low | Возможности оптимизации | node_modules в asar, TSVB всегда, дубли ONNX, локали, кроссплатформенные бинарники |
| CLEAN-01..08 | Low/Info | Дефекты чистоты | test-файлы, «index copy.js», заглушки, AppRun |

## Приложение B. Проверка качества отчёта (MASTER PROMPT §20)

1. Цели сохранены на всех этапах; 2. анализ не сместился только в безопасность (разделы 6, 7, 8 отдельные); 3. все направления в матрице покрытия (§3); 4. архитектура восстановлена по деобфусцированному коду (§2); 5. проблемы имеют локализацию и доказательства (§5, Приложение A); 6. первопричины отделены от проявлений (у каждой проблемы); 7. системное влияние оценено (SEC-01/02 усилены ARC-01/SEC-04/05; REL-01 влияет на старт); 8. производительность — в пределах доступного, с планом измерений и запретом на выводы без бенчмарков (§6); 9. приватность — потоки данных, не только URL (§7); 10. чистота проверена с рисками удаления (§8); 11. рекомендации соответствуют архитектуре (минимальные радиусы, пофазность); 12. альтернативы рассмотрены для ключевых исправлений (asarUnpack vs resourcesPath; safeStorage vs keytar; allowlist vs полное закрытие); 13. критерии проверки есть для каждого задания (§12); 14. не придуманы измерения/уязвимости — песочница помечена как индикативная, CVE сверены с внешними источниками, применимость оговорена; 15. непроверенные области указаны (§3, §10); 16. задание агенту-разработчику полноценное (§12); 17. структура логичная, поводы повторов устранены.
