# Технический отчет по исследованию приложения eXpress (macOS, arm64)

**Объект:** образ `eXpress-3.79.80-arm64.dmg`, полученный по ссылке `https://express.ms/download/dmg-arm64` (редирект на `https://updates.express.ms/desktop/eXpress-3.79.80-arm64.dmg`)
**Метод исследования:** статический анализ (распаковка, деобфускация исходников main-процесса, разбор Mach-O и кодовых подписей, анализ конфигураций и зависимостей)
**Дата отчета:** 2026-12-16
**Отчет подготовлен:** автономный исследователь ПО (по MASTER PROMPT)

---

## 1. Общая информация о приложении

### 1.1. Идентификация

| Параметр | Значение |
| --- | --- |
| Название | eXpress (enterprise-мессенджер) |
| Издатель | ANLIMITED TEKNOLODZHIZ RUS, OOO / Unlimited Technology LLC (© 2026) |
| Идентификатор бандла | `ru.unlimitedtech.express.desktop` |
| Версия | 3.79.80 (build 3.79.80.63751) |
| Платформа | macOS 12.0+ (arm64; в бандле есть prebuild-модули для darwin-x64, win32, linux — приложение кроссплатформенное) |
| Team ID подписи | `NUMFWSGG8Z` (Developer ID, профиль `ProvisionsAllDevices`, действует до 2037-09-27) |
| Тип продукта | Десктопный клиент мессенджера с корпоративной интеграцией (Smart Apps, VDI-редирект Horizon, Kerberos SSO, прокси-цепочки, удаленное управление) |
| Контрольные суммы DMG | SHA256 `82604a144b861358710f0190b3e5a26f268b6b4d0b797ccf78ffe319cf303a69`; MD5 `d8e9b6ef289e5ad6bbfc4aeb5babe56b` |

### 1.2. Технологический стек

- **Electron 39.8.10** (Chromium 142.0.7444.265) — актуальная линейка на дату исследования.
- Main-процесс: JavaScript, **обфусцирован javascript-obfuscator** (строковый массив); исходники лежат в `app.asar` в незаупакованном виде (`electron/src/**`), включая тесты (`.test.js`).
- Renderer: React 18 + Redux/Saga бандл (`build-electron/main.js` 13 МБ, `vendor-main.js` 6.5 МБ), частично обфусцирован.
- Native-модули: `keytar` (Keychain), `fsevents`, `@frontend/electron-clipboard-ex`, `@frontend/electron-shutdown-handler`, собственный **robotjs** (`electron-darwin-universal/robotjs.node` внутри asar), `win-ca`.
- Обновления: **electron-updater 6.0.0** + нативный **Squirrel.Mac**; канал — Yandex Object Storage (`https://storage.yandexcloud.net/updates.express.ms`, из `app-update.yml`) либо URL из серверного конфига (`desktopUpdateUrl`).
- ML-модули: виртуальный фон (MediaPipe/TFLite `selfie_multiclass_256x256.tflite`, `vision_wasm_module_internal.wasm`), шумоподавление (DeepFilterNet: `df_bg.wasm`, `dfn3-model.bin`) — выполняются локально в рендерере.
- Телеметрия/ошибки: Sentry (DSN из серверного конфига + **захардкоженный fallback `https://81fe76…<маскировано>…@sentry.ccsteam.ru/58` в vendor-бандле**); `electron-log` (файл, 20 МБ, rotation).

### 1.3. Состав и архитектура (восстановлено по фактическим данным)

```
eXpress.app
├── Contents/MacOS/eXpress                — лаунчер (52 КБ, arm64, PIE, Hardened Runtime)
├── Contents/Frameworks/
│   ├── Electron Framework.framework      — Chromium/Node (165 МБ, fuses-проволока)
│   ├── eXpress Helper.app                — utility/network процесс
│   ├── eXpress Helper (Renderer).app     — рендерер web-приложения
│   ├── eXpress Helper (GPU).app          — GPU-процесс
│   ├── eXpress Helper (Plugin).app       — plugin-процесс
│   ├── Squirrel.framework                — нативный установщик обновлений (проверка подписи)
│   ├── Mantle.framework, ReactiveObjC.framework
├── Contents/Resources/
│   ├── app.asar (225 МБ)                 — JS-код main+renderer, 38 239 файлов
│   ├── app.asar.unpacked                 — нативные модули (keytar, fsevents, clipboard-ex…)
│   ├── app-update.yml                    — конфиг канала обновлений
│   ├── certs/custom-ca-bundle.pem        — "# Placeholder." (customCA по умолчанию неактивна)
│   ├── kerberos-config.json              — whitelist Kerberos SSO (по умолчанию пуст)
│   ├── virtualBackground/, noiseSuppression/ — ML-модели
│   └── embedded.provisionprofile         — Developer ID профиль (до 2037 г.)
```

Ключевые подсистемы main-процесса (по исходникам):
- **window.js** — главное окно (contextIsolation: on, nodeIntegration: off, **sandbox: off**), crash-recovery (авто-перезагрузка до 3 раз + crash-screen, kill зависшего рендерера через 60 с), `setContentProtection` для приватных звонков.
- **preload.js** — 25+ contextBridge-API, включая `keychainDB`, `basicAuthDB`, `electronFs.readFile`, `robotApi.execute`, `editableExpressConfig`, `diagnostics`, `desktopStreams`, `devTools`.
- **update.js** — electron-updater, `disableDifferentialDownload=true`, авто-загрузка выключена, интервал проверки 6–12 ч.
- **smartAppProxy/** — локальный HTTP-прокси (127.0.0.1:18080–18090) + CertificateValidator + проксирование корпоративных Smart Apps через upstream-прокси с Bearer/ Cookie-авторизацией.
- **remoteControl/** — utilityProcess с robotjs: mouseMove/Click/Scroll, drag, typeString, keyTap — мост через MessagePort к рендереру.
- **certificates/customCA.js** — корпоративные CA + обработчик `certificate-error`.
- **vdi.js** — VMware Horizon redirect (`view-localhost`) с pinning-ом сертификата агента по fingerprint.
- **webResourceCookies.js** — глобальный перехватчик заголовков (CSP/X-Frame-Options/cookies).
- **iframeCommands.js** — автоматизация действий в iframe Smart Apps (поиск элементов, ввод, клик, навигация).
- **desktopLogs.js** — CDP-логирование трафика для поддержки.

Проверка целостности извлеченных данных: SHA256 заголовка `app.asar` совпал с `ElectronAsarIntegrity` из Info.plist (`81325f09…dd70a`); все проверенные Mach-O (лаунчер, 4 хелпера, Squirrel, Mantle) — кодовые подписи Team `NUMFWSGG8Z`, флаг `CS_RUNTIME` (Hardened Runtime), **пересчет хэшей страниц CodeDirectory — 0 несовпадений**. Извлечение байт-в-байт корректно; модификация артефактов не производилась.

### 1.4. Сетевые эндпоинты (инвентаризация)

| Назначение | Хост |
| --- | --- |
| Веб-приложение/API мессенджера | `express.ms`, `dl.express.ms` (файлы), `xlnk.ms` (короткие ссылки) |
| Корпоративные/legacy | `corp.express`, `beta.corp.express`, `web-dev.ccsteam.ru` (в строках бандла) |
| Обновления | `updates.express.ms` → `storage.yandexcloud.net/updates.express.ms` (S3-протокол) |
| Ошибки (Sentry) | из конфига + fallback `sentry.ccsteam.ru` |
| Карты | `api-maps.yandex.ru`, `geocode-maps.yandex.ru`, `yandex.ru/maps`, `maps.googleapis.com` |
| Геолокация по IP | `api.ipgeolocation.io` (IP пользователя передается третьей стороне) |
| Smart Apps / VDI | домены из конфига, `view-localhost` (Horizon) |

---

## 2. Результаты технического аудита

Обозначения статусов: **[Подтвержден]** — воспроизведено статически по коду/бинарным данным; **[Вероятный]** — высокая уверенность, требует runtime-подтверждения; **[Риск]** — архитектурная предпосылка без подтвержденной эксплуатации; **[Инфо]** — замечание.

### 2.1. Информационная безопасность

#### SEC-01 [Подтвержден, High] Отсутствие проверки hostname и свойств CA в обработчике `certificate-error` (customCA)
- **Локализация:** `electron/src/main/certificates/customCA.js` (`app.on('certificate-error')`, `verifyAgainstCustomCA`, `verifyCertChain`).
- **Суть:** при `customCA.enabled=true` (корпоративный конфиг `express-config.json`) любой сертификат, чья цепочка по DN+подписи восходит к загруженному CA, принимается для **любого домена** — проверок hostname, срока действия, basicConstraints/CA-флага, keyUsage нет.
- **Причина:** самодельная реализация проверки цепочки на основе `X509Certificate.issuer/subject/verify()` вместо стандартного валидатора.
- **Последствия:** MITM всего HTTPS-трафика приложения (мессенджер, Smart Apps, обновления через `net`) одним сертификатом целевой CA; держатель **любого leaf-сертификата** корпоративной CA может выпускать собственные «промежуточные» цепочки для любого домена (проверка CA-флага отсутствует).
- **Условия:** активированный customCA (enterprise-развертывание); позиция MITM.
- **Доказательство:** код `verifyCertChain` строит цепочку только по `subject===issuer` и `leaf.verify(issuer.publicKey)`; `preventDefault()` в `certificate-error` без сопоставления URL↔CN/SAN.
- **Достоверность:** высокая.

#### SEC-02 [Подтвержден, High] Глобальное снятие CSP и X-Frame-Options для всего контента сессии
- **Локализация:** `electron/src/main/webResourceCookies.js` → `resetResponseFrameHeaders()` (вешается на `defaultSession.webRequest.onHeadersReceived`).
- **Суть:** для всех ответов, кроме главного фрейма основного окна: удаляется `x-frame-options`, **CSP заменяется на `default-src * 'unsafe-inline' 'unsafe-eval' data: blob:`**, все `Set-Cookie` перезаписываются на `SameSite=None; Secure` (удаляется `SameSite=Lax`).
- **Последствия:** сторонние сайты и Smart Apps теряют CSP (любой XSS на них получает максимум возможностей и право встраивания); CSRF-защиты встроенных сайтов ослаблены (кросс-сайтовые cookies); политика распространяется и на detached-окна Smart Apps.
- **Доказательство:** код перехватчика; вызов `resetResponseFrameHeaders()` при загрузке web-приложения (`main/index.js`).
- **Достоверность:** высокая.

#### SEC-03 [Подтвержден, High] Безусловный мост рендерера к управлению вводом пользователя (robotjs)
- **Локализация:** `main/index.js` (`startRemoteControlProcess`, `remote-control-port-request`, `execute-comand`), `renderer/preload.js` (`robotApi`), `main/remoteControl/*`.
- **Суть:** процесс управления вводом форкается **при каждом запуске** приложения; preload безусловно запрашивает MessagePort и экспортирует `robotApi.execute()` в web-приложение. Команды: перемещение мыши, клики, скролл, drag, **ввод произвольного текста (`typeString`)**, нажатия клавиш. Ограничений по активной сессии удаленной помощи в main-процессе нет.
- **Последствия:** компрометация рендерера (XSS в web-приложении) = управление мышью/клавиатурой машины пользователя (открытие Терминала, набор команд) — фактически RCE в контексте сессии.
- **Доказательство:** `proc.js` исполняет `executeCommand` для любых сообщений; `preload.js` шлет `remote-control-port-request` на старте безусловно; `executor.js` содержит полный набор команд ввода.
- **Достоверность:** высокая.

#### SEC-04 [Подтвержден, High] Инъекция cookies в произвольные домены и редактирование security-конфигурации из рендерера
- **Локализация:** `webResourceCookies.js` (`SET_COOKIES` — `cookies.set` для любого `domain`), `config.js` (`save-express-config` / `app-config` / `load-full-config`), `renderer/preload.js` (`editableExpressConfig.saveSync`, `appConfig.send`).
- **Суть:** web-приложение может (а) устанавливать любые cookies в `defaultSession` для любого домена (по умолчанию `SameSite=None`), (б) **записывать `express-config.json`**, управляющий security-настройками (`customCA.enabled`, `customCA.certPath`), и (в) присылать runtime-конфиг (`app-config`), из которого берутся `desktopUpdateUrl`, Sentry DSN и др.
- **Последствия (цепочка):** компрометация рендерера или серверного конфига → фиксация сессии/перехват аккаунта через подмену cookies; включение MITM-режима SEC-01.
- **Достоверность:** высокая (код подтвержден; эксплуатация требует компрометации рендерера/сервера).

#### SEC-05 [Подтвержден, Medium] `read-file` IPC без ограничения путей
- **Локализация:** `main/index.js` (`ipcMain.handle('read-file')` → `fs.promises.readFile(rendererPath)`).
- **Суть:** рендерер может прочитать **любой файл**, доступный пользователю (SSH-ключи, конфиги, cookies браузеров). Используется легитимно для чтения ML-ассетов.
- **Последствия:** при компрометации рендерера — произвольное чтение файлов с диска.
- **Достоверность:** высокая.

#### SEC-06 [Подтвержден, Medium] Отсутствие обработчиков разрешений сессии
- **Локализация:** отсутствует `session.setPermissionRequestHandler`/`setPermissionCheckHandler` во всем main-процессе (проверено поиском).
- **Суть:** Electron по умолчанию **разрешает** запросы `geolocation`, `notifications`, `midi`, `pointerLock`, `clipboard-sanitized-write`, `display-capture` и др. для всего контента сессии, включая iframe Smart Apps (сторонние веб-приложения).
- **Последствия:** сторонний Smart App может получить геолокацию/уведомления без явного consent-механизма приложения.
- **Достоверность:** высокая (по документации Electron поведение по умолчанию — grant).

#### SEC-07 [Подтвержден, Medium] Послабления Hardened Runtime и незапущенные fuses
- **Факты (из встроенных подписей и fuse-проволоки Electron Framework):**
  - entitlements главного и всех хелперов: `allow-unsigned-executable-memory` + `disable-library-validation` + `allow-jit` (main: + camera, audio-input); app-sandbox отсутствует;
  - fuses: `RunAsNode=ENABLED`, `EnableNodeOptionsEnvironmentVariable=ENABLED`, `EnableNodeCliInspectArguments=ENABLED`, `EnableCookieEncryption=DISABLED`; при этом `EnableEmbeddedAsarIntegrityValidation=ENABLED`, `OnlyLoadAppFromAsar=ENABLED` (настроены корректно).
- **Последствия:** `ELECTRON_RUN_AS_NODE`/`NODE_OPTIONS`/`--inspect` позволяют запускать бинарник как «голый» Node (обход asar-целостности и preload-механизм); cookies Chromium хранятся на диске без шифрования; библиотечная валидация отключена. Это стандартные пункты чек-листа Electron (docs/tutorial/fuses), не выполненные издателем.
- **Достоверность:** высокая.

#### SEC-08 [Подтвержден, Medium] ATS глобально отключен (`NSAllowsArbitraryLoads=true`)
- **Локализация:** `Contents/Info.plist` → `NSAppTransportSecurity`.
- **Суть:** для всех нативных компонентов (Squirrel.Mac NSURLSession, `net.request`) сняты требования ATS, включая `NSAllowsLocalNetworking`. Фактические URL HTTPS, но защита от случайной/навязанной деградации отсутствует (например, `desktopUpdateUrlWin7`-подобные или Kerberos-эндпоинты, заданные http).
- **Достоверность:** высокая.

#### SEC-09 [Подтвержден (версия) / Вероятный (win-сборки), Medium] Устаревший electron-updater 6.0.0
- **Факт:** версия 6.0.0 попадает в диапазон CVE-2024-39698 / GHSA-9jxc-qjr9-vjxq («Code Signing Bypass on Windows», затронуты `<= 6.3.0-alpha.5`, исправлено в `6.3.0-alpha.6`). Уязвимость Windows-only; в macOS-сборке канал обновления защищен нативной проверкой подписи Squirrel.Mac (в бандле присутствуют `SQRLCodeSignature`, `-verifyCodeSignatureOfBundle:`, `SecCodeCopyDesignatedRequirement`, `ElectronSquirrelPreventDowngrades`) — подтверждено строками и структурой фреймворка.
- **Риск:** те же зависимости поставляются в win32-сборках (в бандле присутствуют win32 prebuild-модули) — там bypass валидации подписи при MITM/скомпрометированном update-сервере реален.
- **Дополнительно:** `desktopUpdateUrl` берется из серверного конфига — сервер контролирует канал обновлений (на macOS это компенсируется проверкой подписи, на Windows — нет из-за SEC-09).
- **Достоверность:** версия — подтверждена (`node_modules/electron-updater/package.json`); влияние на win — вероятностное.

#### SEC-10 [Подтвержден (версия), Medium] DOMPurify 2.3.10 — множество опубликованных bypass-ов
- **Факт:** `dompurify@2.3.10` попадает под 15+ advisories Snyk, включая: Prototype Pollution `<2.4.2` (Critical), Prototype Pollution `<2.5.4` (High), XSS bypass `<3.4.17` (High), mXSS через special wrappers `<2.5.9` (Medium), XSS при глубокой вложенности `<2.5.0` (Medium) и др. Минимальная исправленная ветка 2.x — 2.5.9; рекомендуемая — 3.x (текущая 3.5.1).
- **Условия:** DOMPurify применяется в renderer (минифицированный бандл; точное место вызова не локализовано — см. раздел 5, п. В-3). Для мессенджера, рендерящего пользовательский HTML/markdown, это прямой вектор XSS → цепочка к SEC-03/04.
- **Достоверность:** высокая по версии; эксплуатация — вероятностная.

#### SEC-11 [Подтвержден, Low] Запись дампов памяти/heap-snapshot в `~/Downloads` с рендерер-управляемым именем
- **Локализация:** `main/diagnostics.js` (`makeMemoryDumpPath`, `makeHeapSnapshotPath`).
- **Суть:** имя файла собирается конкатенацией аргумента рендерера без санитизации (`path.join(downloads, "heap-<name>-<ts>.heapsnapshot")`) — возможен traversal с фиксированным суффиксом; сами дампы содержат снимки памяти процесса (потенциально токены) и попадают в папку по умолчанию (может синхронизироваться с iCloud).
- **Условия:** включенный feature-flag `memoryDiagnostics`.
- **Достоверность:** высокая.

#### SEC-12 [Подтвержден, Low] Слабое маскирование в CDP-логах поддержки
- **Локализация:** `main/desktopLogs.js` (`enableAdvancedCDPLogging`, `maskHeaderValue`).
- **Суть:** в логи попадают тела запросов (до 2 КБ) и заголовки; маскируется только значение длиннее 80 символов, и лишь наполовину (первая половина сохраняется). При «скачивании логов» (`desktop-logs-*.log`) пользователь может отправить в поддержку файл с телами POST-запросов (пароли/токены в открытом виде, если API так работает) и половинами Authorization.
- **Достоверность:** высокая (механизм), фактическое содержание логов — вероятностное.

#### SEC-13 [Подтвержден, Low] Локальный прокси без аутентификации и без лимитов
- **Локализация:** `main/smartAppProxy/localProxy.js`.
- **Суть:** `LocalProxy` слушает `127.0.0.1:18080–18090` (CONNECT), туннелирует к любому host:port (non-forwarded → direct), без аутентификации, таймаутов и лимита одновременных туннелей; любой локальный процесс может использовать его как открытый прокси/SSRF-реле, а рендерер — исчерпать ресурсы. Bearer-токен и auth-cookie отправляются только внутри TLS-туннеля к upstream-прокси — локальной утечки нет.
- **Достоверность:** высокая (код), риск ограничен localhost.

#### SEC-14 [Подтвержден, Informational] Fallback Sentry DSN на домен вендора
- **Локализация:** `build-electron/vendor-main.js`: `https://81fe76…<маскировано>…@sentry.ccsteam.ru/58`.
- **Суть:** захардкоженный fallback отправляет ошибки (включая URL, локальные контексты) на `sentry.ccsteam.ru` — домен, не относящийся к express.ms; при недоступности основного DSN из конфига телеметрия уходит туда.
- **Дополнительно [Informational]:** `api.ipgeolocation.io` — определение координат по IP через третье лицо (запрос содержит IP пользователя).

#### SEC-15 [Подтвержден, Informational] Открытие произвольных ссылок в системном браузере
- **Локализация:** `window.js` + `smartAppProxy/index.js` (`tryHandleProxyWindowOpen` → `shell.openExternal(url)` для любого не-blank URL из `window.open`).
- **Последствия:** компрометированный рендерер/Smart App может открывать произвольные URL-схемы в ОС (фишинг, цепочки с обработчиками протоколов). Прямого RCE нет.

### 2.2. Корректность и функциональность

#### FUNC-01 [Подтвержден, Low] Опечатка в префиксе раздачи WASM-моделей шумоподавления
- **Локализация:** `main/appProtocol.js`: `"noiseSuppersion/assets/"` (должно быть `noiseSuppression/assets/`).
- **Последствия:** в enterprise-режиме с `app-protocol-config.json` (custom domain) запросы `app://…/noiseSuppression/assets/*` не попадут на нужный каталог → WASM шумоподавления не загрузится (404). На дефолтном развертывании не проявляется (обработчик `app://` не регистрируется).

#### FUNC-02 [Подтвержден, Low] Обработчик `uncaughtException` глушит все исключения процесса
- **Локализация:** `main/update.js` (`process.on('uncaughtException')` — только логирование и реакция на строку `net…`).
- **Последствия:** приложение продолжает работу в неопределенном состоянии после критических ошибок; хрупкая эвристика `message.substring(0,3)==='net'`.

#### FUNC-03 [Подтвержден, Informational] Локальный прокси не обрабатывает plain-HTTP (не-CONNECT)
- **Локализация:** `localProxy.js` — `http.createServer()` без обработчика `request`.
- **Последствия:** HTTP-URL при активном прокси-режиме не проксируются (висящие соединения).

### 2.3. Отказоустойчивость и надежность

**Положительное (проверено):** crash-recovery с лимитом перезапусков и crash-screen; kill зависшего рендерера через 60 с; restart с лимитом для remote-control процесса; atomic-запись (`writeFileSafely`: tmp+rename) для зашифрованного auth-хранилища; лимиты на размер/редиректы при скачивании записей (`recordingDownload.js`); тайм-ауты 60 с на IPC-запросы keychain; очередь сериализации auth-операций (`authEnqueue`); дедупликация имен сохраняемых файлов с reservation-набором (`downloads.js`).

#### REL-01 [Подтвержден, Low] `findFreePort` считает занятыми только порты с активным listener'ом
- **Локализация:** `smartAppProxy/index.js` — подключение к порту `127.0.0.1` без таймаута; медленный/занятый порт может подвесить выбор порта (границы 18080–18090, 11 портов).

### 2.4. Производительность

**Замечания (без измерений — статические наблюдения):**
- `app.asar` 225 МБ: robotjs.node (6 архитектур) и прочие бинарники лежат внутри asar — при каждом запуске маппится весь архив; unpacked-механика для robotjs не использована.
- `electronFs.readFile` возвращает содержимое файла через IPC без потоковой передачи — чтение крупных ML-моделей (~10–16 МБ .wasm/.tflite) целиком через serialized IPC.
- Оценки сложности/профили не проводились (нет динамической среды) — раздел намеренно без утверждений.

### 2.5. Архитектура и качество реализации

#### ARC-01 [Подтвержден, Medium] Рендерер является «твердым ядром» доверия, но не изолирован по привилегиям
Единая preload-поверхность (25+ API, включая файловый доступ, keychain, управление вводом, конфигурацией) доступна web-приложению целиком; нет минимальной привилегии по функциям (разнесение по окнам/сессиям отсутствует). Это корневая причина цепочек SEC-03/04/05.

#### ARC-02 [Подтвержден, Informational] Обфускация main-процесса
Строковый массив + контролируемые имена затрудняют аудит и поддержку (включая собственные тесты), но не является защитой (полностью обращена за минуты — рабочим материалом исследования восстановлены строки).

#### ARC-03 [Подтвержден, Informational] `ELECTRON_DISABLE_SECURITY_WARNINGS="false"` устанавливается в проде (`initApp`) — в текущих версиях Electron переменная имеет смысл только значения `true`; строка с "false" фактически оставляет предупреждения включенными — код намерения не ясен, шум при отладке.

### 2.6. Совместимость, данные и конфиденциальность

- **CONF-01 [Инфо]:** строки `NSCameraUsageDescription` и др. — только на английском (i18n системных диалогов macOS).
- **CONF-02 [Инфо]:** auth-фоллбэк `BasicData` шифруется libsodium secretbox, но ключ хранится рядом (`WebCache` в userData) и дополнительно «привязан» к machineId (IOPlatformUUID) — это защита от казуального копирования, не от локального злоумышленника с правами пользователя.
- **CONF-03 [Инфо]:** обновления проверяются сервером/приложением по версии; `ElectronSquirrelPreventDowngrades` включен — downgrade-атака через Squirrel затруднена (проверено строками фреймворка).
- **CONF-04 [Инфо]:** конфигурация (включая security-параметры) хранится в открытом JSON (`~/Library/Application Support/eXpress/express-config.json`), а также читается `AppConfig.ini`/`AppConfig.json` рядом с бинарником.

### 2.7. Сводная таблица дефектов

| ID | Название | Категория | Критичность | Статус | Достоверность |
| --- | --- | --- | --- | --- | --- |
| SEC-01 | MITM через customCA без hostname/CA-валидации | Безопасность | High | Подтвержден (код) | Высокая |
| SEC-02 | Глобальное снятие CSP/X-Frame-Options, форс SameSite=None | Безопасность | High | Подтвержден (код) | Высокая |
| SEC-03 | Рендерер → управление вводом (robotjs) без гейтинга | Безопасность | High | Подтвержден (код) | Высокая |
| SEC-04 | Инъекция cookies + запись security-конфига из рендерера | Безопасность | High | Подтвержден (код) | Высокая |
| SEC-05 | `read-file` без ограничения путей | Безопасность | Medium | Подтвержден | Высокая |
| SEC-06 | Нет permission handlers (geolocation и др. granted) | Безопасность | Medium | Подтвержден | Высокая |
| SEC-07 | Fuses RunAsNode/NODE_OPTIONS/--inspect ENABLED, cookies не шифруются; послабления entitlements | Безопасность | Medium | Подтвержден | Высокая |
| SEC-08 | ATS `NSAllowsArbitraryLoads=true` | Безопасность | Medium | Подтвержден | Высокая |
| SEC-09 | electron-updater 6.0.0 (CVE-2024-39698, Windows) | Безопасность/Обновления | Medium | Подтвержден (версия) | Высокая/средняя |
| SEC-10 | DOMPurify 2.3.10 (15+ bypass-ов) | Безопасность | Medium | Подтвержден (версия) | Высокая/средняя |
| SEC-11 | Дампы памяти в ~/Downloads, traversal в имени файла | Безопасность/Приватность | Low | Подтвержден (код) | Высокая |
| SEC-12 | Слабое маскирование в логах поддержки | Приватность | Low | Подтвержден | Высокая |
| SEC-13 | Открытый локальный CONNECT-прокси без лимитов | Безопасность | Low | Подтвержден | Высокая |
| SEC-14 | Fallback Sentry на ccsteam.ru; геолокация через ipgeolocation.io | Приватность | Informational | Подтвержден | Высокая |
| SEC-15 | openExternal для произвольных URL из рендерера | Безопасность | Informational | Подтвержден | Высокая |
| FUNC-01 | Опечатка `noiseSuppersion` ломает раздачу WASM | Функциональность | Low | Подтвержден | Высокая |
| FUNC-02 | `uncaughtException` глушит исключения | Надежность | Low | Подтвержден | Высокая |
| FUNC-03 | Прокси не обрабатывает plain-HTTP | Функциональность | Informational | Подтвержден | Высокая |
| REL-01 | `findFreePort` без таймаута | Надежность | Low | Подтвержден (код) | Средняя |
| ARC-01 | Избыточная привилегированность единственного рендерера | Архитектура | Medium | Подтвержден (дизайн) | Высокая |
| ARC-02/03 | Обфускация; бессмысленный `ELECTRON_DISABLE_SECURITY_WARNINGS` | Качество | Informational | Подтвержден | Высокая |
| CONF-01..04 | i18n описаний разрешений; слабая привязка ключа BasicData; открытые конфиги | Данные/Конфиденциальность | Informational | Подтвержден | Высокая |

Существенных подтвержденных дефектов в нативной целостности поставки (подписи, asar-целостность, проверка подписи обновлений Squirrel.Mac, anti-downgrade) **не обнаружено**.

---

## 3. Предложения по дальнейшему выявлению дефектов

1. **Динамический аудит SEC-01/SEC-04 (customCA, cookies):** развернуть тестовый контур с `customCA.enabled=true`, выпустить CA и leaf-сертификаты (в т.ч. с CA:false), поднять MITM-прокси и подтвердить прием сертификатов для посторонних доменов; проверить запись cookies для домена мессенджера через IPC. Ожидаемый результат: подтверждение/опровержение эксплуатации SEC-01, точные условия.
2. **Runtime-верификация fuses (SEC-07):** на macOS-хосте запустить бинарник с `ELECTRON_RUN_AS_NODE=1` и `NODE_OPTIONS=--require` и зафиксировать исполнение произвольного JS вне asar-целостности; проверить `--inspect-brk`.
3. **Локализация применения DOMPurify (SEC-10):** восстановить вызовы в `main.js`/`vendor-main.js` (санитизация сообщений, превью, комментариев), собрать PoC обхода из Snyk/GHSA на актуальном Chromium 142 — проверить, снимаются ли исторические bypass-ы поведением парсера.
4. **Аудит канала обновлений на всех платформах:** получить win32/nsis сборку и проверить воспроизводимость CVE-2024-39698 (SEC-09); на macOS — подменить `desktopUpdateUrl` на тестовый сервер и убедиться, что Squirrel.Mac отклоняет сборку с чужим designated requirement (позитивный тест существующей защиты).
5. **Проверка S3-канала обновлений:** права доступа бакета `updates.express.ms` (публичный листинг/запись), валидность и перекрытие версий, наличие metadata-подписи manifest'а.
6. **Fuzzing deeplink-обработчиков:** `expressapp://` и `exms://` с нестандартными URL (двойное кодирование, `../`, `%00`, очень длинные строки) — цель: обходы регулярных выражений `urlProtocol.js`/`helpers/links.js` и поведение рендерера.
7. **Smart Apps изолированно:** поднять тестовый Smart App и проверить доступность privileged API из iframe (ожидание: contextBridge недоступен кросс-origin iframe — подтвердить фактически), а также действие снятия CSP (SEC-02) на конкретных сценариях.
8. **Remote control (SEC-03):** проверить, отключается ли порт/процесс, когда функция удаленного управления не используется (политикой сервера), и блокируется ли ввод при заблокированном экране (`powerMonitor lock-screen`).
9. **Аудит win32/linux prebuild-модулей** (`electron-clipboard-ex` для win32, `WindowsShutdownHandler.node`, `crypt32*.node`) — они не входят в данный артефакт, но доступны в бандле для darwin; реверс prebuilds win32 на предмет несоответствияBehavior JS-оберткам.
10. **Логи и конфиденциальность (SEC-12):** собрать логи на тестовом аккаунте с активными CDP-логами и оценить фактическое наличие токенов/телефонов в `desktop-logs-*.log`.

---

## 4. Ограничения и непроверенные области

**Выполнено:**
- Скачивание, checksum, валидация DMG (koly v4), полная распаковка; инвентаризация 1620 файлов бандла и 38 239 файлов asar.
- Деобфускация и ревизия **всех 124 файлов main-процесса** (`electron/src/**`), выборочный анализ renderer-бандла, `node_modules/electron-updater`, entitlements всех Mach-O, fuse-проволоки Electron, Info.plist, app-update.yml, provisioning profile, встроенных сертификатов (по данным подписей).
- Статическая верификация целостности: пересчет хэшей страниц CodeDirectory (0 несовпадений), сверка ElectronAsarIntegrity.

**Не выполнено (и почему):**
- **Динамический анализ полностью отсутствует:** артефакт — macOS arm64; песочница исследования — Linux x86_64 без виртуализации macOS/Apple Silicon. Запуск, поведение в runtime, сетевые сессии, реальное влияние degrades — не проверялись.
- **Проверка цепочки доверия подписей до Apple root** (валидность сертификата Developer ID, статус отзыва) — требует связки с ОС macOS (`codesign`/`spctl`); в отчете подтверждена только внутренняя целостность подписей (CDHash/страницы) и принадлежность Team.
- **Renderer-бандл** проанализирован выборочно (строки, ключевые литералы, DSN): полная ревизия 20 МБ минифицированного JS не проводилась; точные места вызова DOMPurify, обработчики сообщений и парсинг deeplink'ов на стороне web-приложения не локализованы.
- **Серверная часть** (`express.ms`, конфиг, S3-бакет) — вне периметра (не принадлежит артефакту); соответствующие проверки — только рекомендации (раздел 3, п. 5).
- Сборки Windows/Linux не исследовались (в данном артефакте только macOS arm64).
- Никаких изменений в артефакт не вносилось; восстановленные (деобфусцированные) исходники являются рабочим материалом и в отчет не включаются.

**Материалы, которые улучшили бы результат:** доступ к macOS-хосту (динамика), win32-сборка, исходники web-приложения (renderer), доступ к тестовому серверу конфигурации, SBOM/версионный манифест издателя.

---

## 5. Приоритетный план устранения проблем

- **P0 (немедленно)**
  - SEC-03: гейтинг remote-control порта (выдавать MessagePort только при активной сессии удаленной помощи; revoke по завершении).
  - SEC-02: убрать глобальное снятие CSP; применять ослабления адресно (по доменам Smart Apps, отдельная сессия/партиция).
  - SEC-01: в `certificate-error` добавить проверку hostname (CN/SAN), срока действия и CA-флагов; либо перейти на стандартный валидатор с `NODE_EXTRA_CA_CERTS`.
- **P1 (высокий)**
  - SEC-04: запретить рендереру запись security-секции конфига (customCA, обновления); cookies — только для явного whitelist доменов Smart Apps.
  - SEC-05: ограничить `read-file` корнем бандла/каталогами ресурсов.
  - SEC-06: ввести `setPermissionRequestHandler` с deny-by-default и явным UI-согласием.
  - SEC-10: обновить DOMPurify до актуальной 3.x (минимум 2.5.9) и прогнать regression на рендеринг сообщений.
  - SEC-09: обновить electron-updater до ≥ 6.6.x для всех платформенных сборок.
- **P2 (средний)**
  - SEC-07: перевернуть fuses (RunAsNode, NODE_OPTIONS, --inspect → DISABLED; EnableCookieEncryption → ENABLED), пересмотреть `allow-unsigned-executable-memory` (оставить только `allow-jit`), оценить включение `disable-library-validation` точечно.
  - SEC-08: убрать `NSAllowsArbitraryLoads`, оставить точечные exception-домены.
  - SEC-11: санитизировать имена файлов дампов, писать в закрытый каталог приложения.
  - SEC-12: маскировать Authorization/Cookie/Set-Cookie полностью; не логировать тела запросов с чувствительными полями.
  - SEC-13: лимиты соединений/таймауты для локального прокси; рассмотреть привязку к сессии.
- **P3 (низкий/улучшения)**
  - FUNC-01: исправить `noiseSuppersion` → `noiseSuppression`.
  - FUNC-02/REL-01: обработчик `uncaughtException` — только для известных сетевых ошибок; таймаут в `findFreePort`.
  - SEC-14: убрать захардкоженный fallback DSN на ccsteam.ru; пересмотреть ipgeolocation.io.
  - CONF-01: локализовать usage-описания; ARC-03: убрать бессмысленную установку `ELECTRON_DISABLE_SECURITY_WARNINGS`.

---

## 6. ЗАДАНИЕ АГЕНТУ-РАЗРАБОТЧИКУ НА ИСПРАВЛЕНИЕ ПРИЛОЖЕНИЯ

Задачи сформулированы как обязательные действия. Выбор инструментов/библиотек остается за агентом-разработчиком. Для пунктов, требующих подтверждения (SEC-10 место применения, SEC-09 win-сборка), сначала выполняется проверка (раздел 3), затем исправление.

### Задача 1 (P0): Гейтинг моста рендерера к управлению вводом
- **Дефект:** SEC-03.
- **Компоненты:** `main/index.js`, `renderer/preload.js`, `main/remoteControl/*`.
- **Целевое поведение:** utilityProcess управления вводом и MessagePort существуют только во время активной сессии удаленной помощи/дистанционного управления; вне сессии `robotApi.execute` и порт недоступны (API возвращают ошибку), процесс не форкается при старте приложения.
- **Обязательные изменения:** (1) создание процесса и порта — по явной команде, сопровождающейся верифицированной активной сессией; (2) закрытие/kill и revoke порта при завершении сессии, блокировке экрана и выходе пользователя; (3) белый список типов команд не расширять.
- **Сохранение функциональности:** сценарий удаленной помощи должен работать без изменений протокола команд.
- **Критерии приемки:** при запуске приложения без активной сессии процесс управления вводом отсутствует (`ps`/utilityProcess-список), `window.robotApi.execute` не действует; при активной сессии команды выполняются; после завершения сессии и на lock-screen команды игнорируются.
- **Проверки:** автотест на lifecycle (fork/kill/revoke), ручной сценарий удаленной помощи, проверка отсутствия регрессий в коде VDI/звонков.
- **Регрессии:** не должно нарушиться отображение курсора (`dragStart/dragEnd` reports) и map-координат.

### Задача 2 (P0): Устранение глобального снятия CSP/X-Frame-Options
- **Дефект:** SEC-02.
- **Компоненты:** `main/webResourceCookies.js`.
- **Целевое поведение:** перехватчик заголовков не применяется к ответам, у которых CSP/X-Frame-Options должны сохраняться; ослабления применяются только к явно разрешенным доменам Smart Apps (конфигурационный список) и только в рамках их партиции/сессии; принудительная перезапись `SameSite=Lax→None` удаляется (кооперативные домены задают SameSite сами, либо настройка — в whitelist).
- **Обязательные изменения:** whitelist доменов; отдельная `session` (partition) для Smart Apps; запрет касаться заголовков ответов основного приложения.
- **Критерии приемки:** для доменов вне whitelist CSP/X-Frame-Options сохраняются (проверяется GET-запросом и в DevTools); Smart Apps из whitelist загружаются и авторизуются как прежде.
- **Проверки:** интеграционные тесты на 3–5 корпоративных Smart Apps; проверка отсутствия регрессий авторизации (cookies) в iframe.

### Задача 3 (P0): Корректная валидация сертификатов в customCA
- **Дефект:** SEC-01.
- **Компоненты:** `main/certificates/customCA.js`, `main/smartAppProxy/certificateValidator.js` (аналогичная логика).
- **Целевое поведение:** сертификат принимается только если: hostname запроса совпадает с CN/SAN сертификата; цепочка валидна по датам (notBefore/notAfter); все промежуточные элементы имеют CA=true (basicConstraints) и допустимое keyUsage; корневой элемент входит в configured CA set. Самоподписанный лист принимается только при явном pinning-е по fingerprint (как сделано для Horizon).
- **Обязательные изменения:** добавить hostname-проверку по URL события; проверку дат; проверку basicConstraints/keyUsage; не принимать листы в роли issuers. Для `certificateValidator` Smart Apps — сохранить pinning по hostname (уже есть), но добавить проверку дат.
- **Критерии приемки:** MITM-сертификат от скомпрометированного leaf CA-класса отклоняется; валидный корпоративный прокси-сертификат (с корректным SAN) принимается; истекший сертификат отклоняется.
- **Проверки:** юнит-тесты цепочек (валидная, cross-signed, expired, leaf-as-CA, hostname mismatch); ручной MITM-сценарий.

### Задача 4 (P1): Отрезание у рендерера права изменять security-конфигурацию
- **Дефект:** SEC-04.
- **Компоненты:** `main/config.js`, `renderer/preload.js` (`editableExpressConfig`, `appConfig`), `webResourceCookies.js` (`SET_COOKIES`).
- **Целевое поведение:** (1) `save-express-config` сохраняет пользовательские настройки (тема, язык, загрузки и т.п.), но поля `customCA`, `desktopUpdateUrl*`, `updateEnabled`, списки прокси игнорируются/восстанавливаются из доверенного источника; (2) runtime-конфиг `app-config` для security-полей принимается только из защищенного канала (например, верифицируется при получении), рендерер не может его перезаписать; (3) `SET_COOKIES` ограничен доменами Smart Apps из whitelist.
- **Критерии приемки:** из рендерера невозможно включить `customCA.enabled` или сменить `desktopUpdateUrl` (проверка в тесте); cookie для домена мессенджера через IPC установить нельзя.
- **Проверки:** юнит-тесты на конфиг-мерж; интеграционный тест IPC.

### Задача 5 (P1): Ограничение `read-file`
- **Дефект:** SEC-05.
- **Компоненты:** `main/index.js`, `renderer/preload.js` (`electronFs`).
- **Целевое поведение:** чтение разрешено только из каталогов бандла (`resourcesPath`, `__dirname`, ML-ассеты); пути нормализуются и проверяются на выход за пределы корня.
- **Критерии приемки:** запрос `~/`, `..`, `/etc/passwd` возвращает ошибку; ML-модели загружаются как прежде.
- **Проверки:** юнит-тесты на traversal; smoke-тест виртуального фона/шумоподавления.

### Задача 6 (P1): Введение permission handlers
- **Дефект:** SEC-06.
- **Компоненты:** main-процесс (инициализация сессий), возможно UI рендерера.
- **Целевое поведение:** `setPermissionRequestHandler` deny-by-default; allow-list только для `media` (камера/микрофон — по системному TCC), `fullscreen`, `pointerLock` для основного приложения; `geolocation`/`notifications` — по явному согласию пользователя; сторонние фреймы — deny с логом.
- **Критерии приемки:** тестовый Smart App, запрашивающий geolocation, получает отказ; камера/микрофон в звонках работают.

### Задача 7 (P1): Обновление уязвимых зависимостей
- **Дефекты:** SEC-10 (DOMPurify 2.3.10), SEC-09 (electron-updater 6.0.0).
- **Компоненты:** `package.json`, сборка renderer, `node_modules/electron-updater`.
- **Целевое поведение:** DOMPurify ≥ 3.5.x (или последняя 2.x ≥ 2.5.9 при несовместимости API); electron-updater ≥ 6.6.x для всех платформенных сборок; отключение differential-updates на Windows сохраняется до подтверждения исправления CVE-2024-39698.
- **Критерии приемки:** `npm audit`/Snyk не показывает известных advisories для этих пакетов; smoke-тесты обновления на mac/win; regression-тесты санитизации контента сообщений.
- **Проверки:** полная сборка всех платформ; тестовый канал обновлений.

### Задача 8 (P2): Перевод fuses и ужесточение entitlements
- **Дефект:** SEC-07.
- **Компоненты:** конфигурация сборки (electron-builder), `entitlements.mac.plist`.
- **Целевое поведение:** fuses: `RunAsNode=DISABLE`, `EnableNodeOptionsEnvironmentVariable=DISABLE`, `EnableNodeCliInspectArguments=DISABLE`, `EnableCookieEncryption=ENABLE` (с миграцией: существующие cookies при первом запуске могут потребовать ре-логина — предусмотреть UX); entitlements: убрать `allow-unsigned-executable-memory`, оставить `allow-jit`; `disable-library-validation` — только если он реально требуется нативным модулям (проверить keytar/fsevents/robotjs на загрузку без него).
- **Критерии приемки:** запуск с `ELECTRON_RUN_AS_NODE=1` и `NODE_OPTIONS=--require …` не исполняет посторонний код; `--inspect` не открывает порт; cookies шифруются (проверка содержимого Cookies-DB); приложение работает на macOS 12–15 arm64/x64.
- **Проверки:** тесты запуска, полный smoke всех функций (звонки, ML-фоны, обновления).

### Задача 9 (P2): ATS и дампы памяти
- **Дефекты:** SEC-08, SEC-11.
- **Компоненты:** `Info.plist`, `main/diagnostics.js`.
- **Целевое поведение:** `NSAllowsArbitraryLoads=false` (оставить exceptions для `127.0.0.1`/`localhost` и, при необходимости, для корпоративных http-доменов из конфига — точечно); имена файлов дампов — только из генерируемых приложением значений (аргумент рендерера либо отбрасывается, либо санитизируется до `[A-Za-z0-9_-]{0,64}`); дампы писать в каталог приложения (`userData/diagnostics`), а не в `~/Downloads`; авто-удаление дампов старше N дней.
- **Критерии приемки:** ATS-проверка (`nscurl`/аналог) — http к произвольным доменам блокируется нативным стеком; traversal-имя не создает файлов вне каталога дампов.

### Задача 10 (P2): Логи поддержки и приватность
- **Дефект:** SEC-12, SEC-14.
- **Компоненты:** `main/desktopLogs.js`, сборка renderer (Sentry init).
- **Целевое поведение:** в CDP-логах полностью маскируются `Authorization`, `Cookie`, `Set-Cookie`, `Proxy-Authorization`; тела запросов логируются только при явном opt-in «расширенная диагностика» и по умолчанию вырезаются поля-кандидаты (password/token/phone) по схеме; fallback Sentry DSN на ccsteam.ru удаляется (ошибки без DSN из конфига не отправляются никуда).
- **Критерии приемки:** в сгенерированном `desktop-logs-*.log` отсутствуют полные заголовки аутентификации и тела с токенами; при отсутствии DSN в конфиге исходящий трафик к Sentry отсутствует.

### Задача 11 (P2): Локальный прокси — лимиты
- **Дефект:** SEC-13.
- **Компоненты:** `main/smartAppProxy/localProxy.js`.
- **Целевое поведение:** ограничение одновременных CONNECT-туннелей (например, 64), таймаут установления upstream-соединения (например, 10 с) и idle-таймаут; отклонение туннелей к `169.254.169.254` и другим метаданным/loopback-адресам; логирование отклонений.
- **Критерии приемки:** массовое открытие туннелей не исчерпывает файловые дескрипторы; поведение Smart Apps без деградации.

### Задача 12 (P3): Функциональные и гигиенические исправления
- **Дефекты:** FUNC-01, FUNC-02, FUNC-03, REL-01, ARC-03, CONF-01, SEC-15 (осознанно задокументировать решение).
- **Обязательные изменения:** исправить `noiseSuppersion`→`noiseSuppression`; в `uncaughtException` обрабатывать только известные классы сетевых ошибок, остальные — лог и безопасное завершение; добавить обработку plain-HTTP в прокси или явно отклонять с ошибкой; таймаут 1 с в `findFreePort`; удалить установку `ELECTRON_DISABLE_SECURITY_WARNINGS`; локализовать `NS*UsageDescription` (ru/en минимум); зафиксировать в документации поведение `openExternal` для внешних ссылок (или добавить interstitial-подтверждение для не-http(s) схем).
- **Критерии приемки:** smoke-тест enterprise-режима с custom domain (WASM шумоподавления загружается); юнит-тесты на перечисленные исправления.

### Общие требования ко всем задачам
- Не изменять публичные IPC-контракты без версии схемы; обновить `constants` и тесты.
- Все изменения — с сохранением совместимости конфигов (`express-config.json`, `AppConfig.ini`, `app-update.yml`) и server-side API.
- После каждой задачи — полный regression-набор: звонки (аудио/видео/шаринг экрана), Smart Apps (proxy-режим и detached), VDI (Horizon), Kerberos SSO, обновления (macOS zip через Squirrel), виртуальный фон/шумоподавление, уведомления, автозапуск.
- Не включать в поставку новые secrets; секреты из отчета не извлекать (значения маскированы намеренно).
- Подтверждение гипотез (раздел 3, п. 3–4) выполнять до изменения зависимостей SEC-10/SEC-09 на win-платформе; на macOS исправления безопасны независимо от исхода проверки.

---

## 7. Самопроверка отчета

- Идентификация артефакта: подтверждена файлами бандла, подписями (Team `NUMFWSGG8Z`), provision profile («Express enterprise messenger»).
- Покрытие компонентов: main-процесс — 100% файлов ревизованы (124/124 после деобфускации); рендерер — выборочно (ограничение зафиксировано); нативные фреймворки — структуры/строки/подписи; updater — исходник.
- Факты отделены от гипотез: каждый дефект имеет статус и достоверность; runtime-зависимые выводы помечены как вероятные.
- Ограничения явно перечислены (раздел 4), дополнительные проверки — раздел 3, план — раздел 5, задание — раздел 6.
- Секреты маскированы (Sentry DSN; иных секретов/токенов в артефакте не обнаружено — ключи Yandex Maps/Generic API приходят из серверного конфига).
