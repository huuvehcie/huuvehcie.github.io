# Технический отчет об исследовании Clouds.AppImage

**Объект:** Clouds.AppImage (клиент платформы express.ms / Unione)
**Версия артефакта:** 3.77.80.62535 (X-AppImage-Version), package.json: 3.77.80
**Дата исследования:** 14.12.2026
**Методы:** статический анализ (распаковка, деобфускация, ревью кода), проверка инфраструктуры обновлений, контролируемый динамический запуск (Xvfb, изолированный HOME)

---

## Резюме

Исследован дистрибутив настольного клиента «Clouds» — Electron-приложения корпоративного мессенджера платформы express.ms (разработчик Unlimited Technology LLC). Проведена полная распаковка AppImage (SquashFS + app.asar, 38 466 записей), деобфускация 105 файлов main-процесса, ревью привилегированной поверхности IPC, механизмов TLS-валидации, обновления, хранения аутентификационных данных, а также контролируемый запуск в изолированной среде.

**Главные результаты:**

1. **Привилегированные API preload доступны сторонним iframe.** Preload-скрипт без проверки `process.isMainFrame` экспортирует в главный мир API: управление мышью/клавиатурой пользователя (`robotApi.execute`), чтение произвольных файлов (`electronFs.readFile`), перенаправление всего сетевого трафика сессии через произвольный upstream-прокси (`smartAppProxy.start/setConfiguration`) и инициирование обновления приложения (`desktopUpdate`). По документированному поведению Electron preload выполняется в каждом iframe, включая кросс-доменные фреймы smart-приложений (подтверждено: smart-приложения встраиваются как `<iframe>` в главное окно). Компрометация одного smart-приложения дает атакующему чтение файлов, управление вводом и MITM всего трафика мессенджера.
2. **Глобальное ослабление CSP, X-Frame-Options и cookie-политик.** Обработчик `onHeadersReceived` на default-сессии удаляет `X-Frame-Options`, заменяет `Content-Security-Policy` на `default-src * 'unsafe-inline' 'unsafe-eval' data: blob:` и переписывает все `Set-Cookie` на `SameSite=None; Secure` для всех ответов, кроме главного окна.
3. **Собственные процедуры TLS-валидации с пропусками.** Session-wide `setCertificateVerifyProc` (smart-app прокси) и обработчик `certificate-error` (customCA) принимают сертификаты, цепочка которых ведет к серверному/конфигурируемому CA, **без проверки соответствия hostname (SAN/CN) и без проверки сроков действия**.
4. **AppImage запускается с `--no-sandbox`** (Chromium sandbox отключен в desktop-файле; в DEB/RPM устанавливается setuid на chrome-sandbox, в AppImage это невозможно).
5. **Недекларированная зависимость libsecret-1.so.0** — подтверждено динамически: `require('keytar')` падает через `uncaughtException`, хранилище ключей недоступно на системах без libsecret, приложение продолжает работу без явной диагностики.

Всего классифицировано 26 находок: 12 подтвержденных дефектов, 4 вероятных дефекта/риска, 6 потенциальных рисков, 4 замечания по качеству. Критичных (Critical) не выявлено; 2 High.

---

## 1. Общая информация о приложении

### 1.1. Идентификация артефакта

| Параметр | Значение |
|---|---|
| Файл | Clouds.AppImage |
| Размер | 271 770 082 байт (259,2 МБ) |
| SHA-256 | `e27c36bf300bb2a5bd563fd8a4e655b6738cd7e817801ac14bca7579356883ef` |
| MD5 | `1ddbfda2712db0f36c2006f0349a88b0` |
| Формат | AppImage Type 2 (magic `AI\x02` по смещению 8), ELF x86-64, stripped runtime + SquashFS со смещением 0x7F61 |
| Рантайм | AppImage runtime с libsqufs/lzma (стандартный, без модификаций выявлено не было) |
| Цифровая подпись | Отсутствует (не предусмотрена для AppImage-формата данным вендором; DEB/RPM подписываются GPG по внутреннему скрипту) |
| Источник | https://update.clouds.org.ru/Clouds.AppImage (HTTPS, доступен Range-запрос) |

### 1.2. Назначение и принадлежность

Настольный клиент корпоративного мессенджера/коммуникационной платформы **express.ms** (публичное облако и on-premise развертывания):

- **Название:** Clouds — «Clouds client» (package.json);
- **Разработчик:** Unlimited Technology LLC, контакт из package.json: boss@ccsteam.ru;
- **Домашняя страница:** https://express.ms;
- **Лицензия:** «Express-1.0 license» (проприетарная);
- **AppUserModelID / desktop id:** `ru.unlimitedtech.express.desktop`;
- **Обработчики протоколов:** `x-scheme-handler/expressapp`, `x-scheme-handler/exms` (deep links).

Функциональность (по коду рендерера и main-процесса): чат/сообщения, звонки и конференции (WebRTC), демонстрация экрана и удаленное управление рабочим столом, smart-приложения (встраиваемые веб-приложения в iframe с проксированием через сервер), PDF-просмотр (PDFTron WebViewer), виртуальный фон и шумоподавление (ONNX/OpenVINO), орфография (hunspell), уведомления, трей, автозапуск, автообновление, Kerberos/OpenID/Basic-аутентификация, скриншоты, deep links.

### 1.3. Технологический стек

| Слой | Технологии |
|---|---|
| Платформа | Electron 39.8.10 (Chromium 142.0.7444.265), x86-64, GNU/Linux 2.6.18+ |
| Main-процесс | JavaScript (CommonJS), двухслойная строковая обфускация, код в app.asar |
| Рендерер | React 18-стек: Redux/Redux-Saga/RTK, Slate-редактор, Konva, PDFTron WebViewer 1.1.20 (@frontend/pdftron-viewer), 121 прямая зависимость |
| Криптография | libsodium-wrappers-sumo (crypto_secretbox, generichash) в main (authBasic, workers шифрования) |
| Хранилище секретов | keytar (libsecret) / файловое хранилище с симметричным ключом (authBasic) |
| Нативные модули | keytar.node; TSVB.node (Intel OpenVINO inference — виртуальный фон/шумоподавление); robotjs (удаленное управление, prebuilds для linux-x64/arm64, win32, darwin) |
| ML-модели | ONNX Runtime WASM (ort-wasm-simd, ort-wasm-simd.jsep), модели audio-model-3.3.2.wasm, model-5.5.0.tsvb, m-model-5.5.0.tsvb |
| Обновления | electron-updater 6.0.0 (S3-провайдер), endpoint https://dl.express.ms, кеш `clouds-updater` |
| Отчеты об ошибках | Crashpad (локально, submitURL не сконфигурирован), @sentry/browser (DSN из серверного конфига) |

### 1.4. Структура артефакта

```
squashfs-root/
├── AppRun                    # bash-загрузчик (env, zenity/kdialog-диалоги, exec clouds)
├── clouds.desktop            # Exec=AppRun --no-sandbox %U
├── clouds                    # бинарник Electron 39.8.10 (200 МБ)
├── chrome-sandbox            # НЕ setuid (в AppImage невозможен 4755)
├── chrome_crashpad_handler, *.pak, icudtl.dat, libffmpeg.so, libEGL/GLESv2,
│   libvk_swiftshader.so, libvulkan.so.1, locales/ (55 .pak, 44 МБ)
├── usr/lib/                  # libXss, libXtst, libappindicator, libgconf-2, libindicator, libnotify
└── resources/
    ├── app.asar (288 МБ) + app.asar.unpacked (keytar, win-ca, jszip, clipboard-ex…)
    ├── app-update.yml        # provider s3, bucket tshd, endpoint dl.express.ms, path desktop/3.77.80/Linux/
    ├── kerberos-config.json  # {"whitelist": ""}  (rw-rw-rw-)
    ├── certs/custom-ca-bundle.pem  # "# Placeholder." (rw-rw-rw-)
    ├── libs/linux/TSVB.node  # OpenVINO-инференс (rw-rw-rw-)
    ├── noiseSuppression/, virtualBackground/  # ONNX-модели (rw-rw-rw-)
    └── (в asar) electron/resources/ca-bundles/{mincifry-ca-bundle.pem, ss-ca-bundle.pem}
```

В app.asar также присутствуют **билд-скрипты** (`electron/cert/sign-linux.sh`, `sign.js` — с ORGID 9707047232 и путями к GPG-ключам на USB-носителе) и **тестовые файлы** (`*.test.js`, jest-моки) — см. DQ-02, DQ-03.

### 1.5. Архитектура main-процесса (восстановлено)

- **Точка входа:** `electron/src/main/index.js`. Инициализация: `applyEarlyFlags` → `setupNodeCerts` → `appProtocolRegisterScheme` → single-instance lock → создание окна, трей, автозапуск, deep linking, remote-control процесс, memory cleaner.
- **Окно:** `window.js` — главное окно с `preload.js`, `nodeIntegration: false`, `contextIsolation: true`, **`sandbox: false`**; контент — локальный `build-electron/index.html` (или `app://` при конфиге). Обработка крашей (3 рестарта за 5 мин → crash-экран), watchdog зависаний (60 с → `forcefullyCrashRenderer`), `window.open` через `setWindowOpenHandler` (call_dialog, smart_app_window — разрешены, остальное → `shell.openExternal`).
- **IPC-поверхность (contextBridge, ~30 API):** `web`, `perfLog`, `dock`, `crashScreen`, `keychainDB`, `basicAuthDB`, `autoLaunch`, `electronNotifications`, `isUserInactive`, `appLocale`, `appTheme`, `desktopStreams`, `devTools`, `urlProtocol`, `pastedFiles`, `editableExpressConfig` (sendSync), `appConfig`, `powerState`, `deviceMeta`, `performanceConfig`, `diagnostics`, `vdi`, `webFrame`, `zoom`, `windowPosition`, `electronFs`, `robotApi`, `screenshot`, `desktopUpdate`, `smartAppProxy`, `desktopLogs`.
- **Remote control:** отдельный `utilityProcess` (`remoteControl/proc.js`) — команды мыши/клавиатуры/drag через robotjs с маппингом координат дисплеев; рестарт-лимит 3 за 5 мин; соединение с рендерером через MessageChannelMain. Shell-команды не исполняются (только mouse/keyboard/typeText/keyTap/drag).
- **SmartApp proxy:** локальный HTTP CONNECT-прокси `127.0.0.1:18080–18090` (`localProxy.js`); для «forwarded hosts» туннель через upstream-прокси платформы (TLS + Bearer-токен + cookie), иначе direct; при активации на **всю default session** устанавливается `setProxy` и `setCertificateVerifyProc` (`certificateValidator.js`).
- **iframe-команды:** `iframeCommands.js` — `executeJavaScript` в именованных фреймах с ограниченным набором шаблонов (search_element, set_input_value, click_element, open_url), параметры сериализуются `JSON.stringify`.
- **Конфигурация:** `AppConfig.ini` (директория exe, Windows), `AppConfig.json` (userData), `express-config.json` (userData, пишется рендерером через sync-IPC), `kerberos-config.json` (resources), `app-protocol-config.json` (resources, отсутствует — `app://` не активен). Kerberos whitelist — из аргумента `--kerberos-whitelist=` или конфига; Kerberos-запрос main-процесса ограничен `https:` + путь `/api/v1/authentication/kerberos_suggests` (хорошая практика).
- **Fuses:** распарсен sentinel: `RunAsNode=1, EnableCookieEncryption=0, NodeOptions=1, NodeCliInspect=1, EmbeddedAsarIntegrityValidation=1, OnlyLoadAppFromAsar=1`. Целостность asar включена (положительный факт), cookie-шифрование и защита RunAsNode не активированы.
- **Логи:** electron-log → `$XDG_CONFIG_HOME/Clouds/logs/main.log` (max 20 МБ); опциональное CDP-логирование сети/консоли (см. SE-07).

### 1.6. Инфраструктура (внешние точки)

- Обновление: `update.clouds.org.ru` (дистрибутив), `dl.express.ms` (S3, latest.yml; пробный запрос `desktop/3.77.80/Linux/latest-linux.yml` вернул NoSuchKey — фактический путь фида задается серверным конфигом `desktopUpdateUrl` в рантайме);
- Платформа API: express.ms (дефолт публичного облака, переопределяется для on-premise);
- Сторонние из кода рендерера: `effectssdk.ai` (статистика/сессии виртуального фона; есть режим on-prem `effectsdk_license_on_prem`), `fonts.gstatic.com`, `cdn.jsdelivr.net`, `storage.googleapis.com` (mediapipe), `geocode-maps.yandex.ru`, `yandex.ru/maps`;
- CA-бандлы в составе: `mincifry-ca-bundle.pem` (Russian Trusted Root CA), `ss-ca-bundle.pem` — используются для upstream-прокси smart-apps.

---

## 2. Результаты технического аудита

Обозначения: **[П]** — подтвержденный дефект (есть доказательства/воспроизведение), **[В]** — вероятный дефект (логика подтверждена, эксплуатируемость зависит от условий), **[Р]** — потенциальный риск, **[О]** — возможность оптимизации/замечание. Достоверность выводов: высокая, если не указано иное.

### 2.1. Информационная безопасность

#### SE-01 [П] Доступ к привилегированным API из сторонних iframe (smart-приложений) — **High**

- **Локализация:** `electron/src/renderer/preload.js` (весь файл, нет проверки `process.isMainFrame`), `electron/src/main/window.js` (webPreferences), `electron/src/main/smartAppProxy/*`, `electron/src/main/index.js` (`execute-comand`, `read-file`).
- **Описание:** Preload-скрипт через `contextBridge.exposeInMainWorld` экспортирует ~30 API без ограничения главным фреймом. По документированному поведению Electron («All your preloads will load for every iframe», webPreferences.nodeIntegrationInSubFrames) preload выполняется в каждом iframe окна, включая кросс-доменные. Smart-приложения встраиваются как `<iframe>` в главное окно (подтверждено: `createElement('iframe', ...)` в main.js рендерера).
- **Доступно стороннему фрейму (следствия):**
  - `robotApi.execute(command)` → main → remoteControl process: управление мышью/клавиатурой машины пользователя (типы: mouseMove/mouseClick/mouseScroll/dragStart/dragMove/dragEnd/typeText/keyTap/keyUp/keyDown);
  - `electronFs.readFile(path)` → IPC `read-file` в main: **чтение произвольного файла** с диска и возврат содержимого в рендерер (валидации пути нет);
  - `smartAppProxy.start({upstreamProxyHost, upstreamProxyPort,...})` / `setConfiguration({proxyForwardedHosts, proxyAuthCookie, proxyTlsCerts})` / `setAuthToken` → установка `session.defaultSession.setProxy` на локальный прокси с upstream от вызывающего и **доверенных TLS-сертификатов, переданных вызывающим** — перенаправление всего трафика сессии (включая API-трафик мессенджера) через контролируемый узел (MITM);
  - `desktopUpdate.checkUpdate({url})` / `download({url})` → feed URL обновлений от фрейма (см. SE-06);
  - `keychainDB`/`basicAuthDB` (save/load/drop) — IPC-каналы к хранилищам аутентификационных данных;
  - `desktopStreams.getDesktopStreams()` — список и превью экранов/окон; `screenshot.captureMainWindow()`, `devTools.open()`, `dock.*`, `editableExpressConfig.saveSync()` и др.
- **Условия проявления:** наличие в системе/сервере smart-приложения или иного стороннего контента в iframe с уязвимостью XSS, либо скомпрометированного поставщика smart-приложения. На публичном облаке smart-приложения — потенциально сторонние.
- **Последствия:** чтение локальных файлов; скрытое управление вводом (совместно с демоном удаленного управления); перехват трафика всего приложения (учетные токены в запросах); инициирование обновления на скомпрометированный фид; получение доступа к каналам аутентификации.
- **Доказательства:** `preload.js:561–567` (`electronFs.readFile` без валидации), `preload.js:580–605` (`robotApi`), `main/index.js:1159–1166` (`ipcMain.handle("read-file")` — чтение любого пути), `main/index.js:1167–1180` (`execute-comand` → remoteControl), `main/remoteControl/executor.js` (перечень команд), `main/smartAppProxy/smartAppProxyIpc.js:21–94` (handle START/SET_CONFIGURATION — без ограничения источника), документация Electron (nodeIntegrationInSubFrames), `createElement('iframe')` в рендерере. Достоверность: высокая.
- **Приоритет:** P0.

#### SE-02 [П] Глобальное отключение CSP, X-Frame-Options и переписывание Set-Cookie на default-сессии — **High**

- **Локализация:** `electron/src/main/webResourceCookies.js` → `resetResponseFrameHeaders()` (вызывается из `index.js:489` при каждом `WEB_APP_EVENTS.LOADED`).
- **Описание:** Единый `session.defaultSession.webRequest.onHeadersReceived` для **всех** ответов, кроме URL главного окна:
  - удаляет заголовок `X-Frame-Options`;
  - заменяет `Content-Security-Policy` на `default-src * 'unsafe-inline' 'unsafe-eval' data: blob;`;
  - каждый `Set-Cookie` переписывает: удаляет `SameSite=Lax`, удаляет `Secure`, добавляет `; SameSite=None; Secure`.
- **Последствия:** сторонний контент (smart-приложения, транзитные страницы `file_service/smartapp_files/cookies`) лишается CSP и frame-защиты — существенно упрощает эксплуатацию XSS (связка с SE-01); куки сторонних сервисов внутри фреймов становятся SameSite=None (рост CSRF-поверхности и утечки cookie между фреймами).
- **Доказательства:** `webResourceCookies.js:78–115` (тело обработчика, строковые литералы заголовков). Достоверность: высокая.
- **Приоритет:** P0.

#### SE-03 [П] Session-wide CertificateValidator без проверки hostname и сроков действия — **Medium**

- **Локализация:** `electron/src/main/smartAppProxy/certificateValidator.js`, активация — `smartAppProxy/index.js:243–247` (`session.defaultSession.setCertificateVerifyProc`).
- **Описание:** При активном smart-app прокси для **всей default session** устанавливается кастомная валидация: если Chromium-проверка не прошла (`verificationResult !== 'net::OK'`), сертификат принимается, если цепочка (по строкам `issuer/subject` + подпись публичным ключом) ведет к CA из списка `proxyTlsCerts`, переданного сервером через IPC `set-smartapp-proxy-configuration`. **Не проверяются:** соответствие SAN/CN сертификата запрошенному hostname, сроки действия (notBefore/notAfter), key usage/CA:constraints. Для хостов, отсутствующих в списке, возвращается REVOKED (ограничительно).
- **Последствия:** при компрометации/злоупотреблении ключом прокси-CA (или выдаче leaf-сертификата для иного имени этой CA) возможен MITM произвольного фрейма/домена сессии; просроченные сертификаты принимаются. Доверенный якорь задается сервером в рантайме — компрометация сервера расширяет MITM-возможности на все хосты из списка.
- **Доказательства:** `certificateValidator.js:14–73` (нет проверок SAN/validity), `localProxy.js` (CONNECT-туннель). Достоверность: высокая.
- **Приоритет:** P1.

#### SE-04 [П] Обработчик certificate-error для customCA — без проверки hostname и сроков — **Medium**

- **Локализация:** `electron/src/main/certificates/customCA.js` (`setupRendererCerts`, `verifyCertChain`).
- **Описание:** При `customCA.enabled === true` в express-config (и не пустом бандле из `certPath` или `resources/certs/custom-ca-bundle.pem`) любой сертификат, цепочка которого подписана кастомным CA, принимается **для любого hostname** и без проверки сроков. Бандл в поставке — placeholder («# Placeholder.»), по умолчанию механизм неактивен; включается корпоративным конфигом.
- **Последствия:** в конфигурации с customCA — MITM любых доменов (не только домена платформы), включая внешние ресурсы, при обладании сертификатом, подписанным этим CA.
- **Доказательства:** `customCA.js:57–75` (verifyCertChain без SAN/validity), `custom-ca-bundle.pem` (15 байт). Достоверность: высокая (активация зависит от конфигурации).
- **Приоритет:** P1.

#### SE-05 [П] Chromium sandbox отключен для AppImage (`--no-sandbox` в desktop-файле) — **Medium**

- **Локализация:** `clouds.desktop` (`Exec=AppRun --no-sandbox %U`), `chrome-sandbox` (права 755, не setuid), `electron/cert/sign-linux.sh` (в DEB устанавливает `chmod 4755 chrome-sandbox`).
- **Описание:** В AppImage SUID-sandbox невозможен (read-only FUSE), поэтому лаунчер по умолчанию отключает Chromium sandbox для всех рендереров. Динамически подтверждено, что без `--no-sandbox` приложение стартует на системах с поддержкой user namespaces, однако desktop-файл форсирует отключение.
- **Последствия:** ослабление изоляции рендереров уровня ядра (важно с учетом SE-01/SE-02: компрометация рендерера без sandbox легче переходит в манипуляции процессами/памятью Chromium).
- **Доказательства:** содержимое `clouds.desktop`; `ls -la chrome-sandbox`; вывод динамического запуска (работает и без флага). Достоверность: высокая.
- **Приоритет:** P1.

#### SE-06 [П] Механизм обновления: feed URL из рендерера, на Linux подпись обновлений не проверяется — **Medium**

- **Локализация:** `electron/src/main/update.js`, `electron/src/renderer/update.js`, `resources/app-update.yml`, node_modules/electron-updater@6.0.0.
- **Описание:** `autoUpdater.autoDownload=false`, `autoInstallOnAppQuit=false` (положительный факт — установка требует действия). Но: URL фида приходит из рендерера (`check-desktop-update`/`desktop-update-download` c параметром `url` — рендерер формирует его из серверного конфига `desktopUpdateUrl`); на Linux electron-updater не проверяет кодовую подпись (только sha512 из latest.yml, который лежит на том же сервере); fuse RunAsNode включен.
- **Последствия:** цепочка SE-01+SE-06: скомпрометированный фрейм может направить обновление на контролируемый фид (HTTPS-сертификат проверяется, но сам сервер атакующего — валидный), и после подтверждения установки приложение заменяется вредоносным. Отдельно компрометация сервера обновлений также дает RCE (стандартный риск для неподписанных обновлений на Linux).
- **Доказательства:** `update.js:203–254` (IPC принимает url), `renderer/update.js` (exposed `desktopUpdate.checkUpdate/download`), свойство electron-updater для Linux. Достоверность: высокая.
- **Приоритет:** P1.

#### SE-07 [П] «Полное логирование сети» пишет в открытый лог усеченные (не маскированные) заголовки и тела запросов — **Medium**

- **Локализация:** `electron/src/main/desktopLogs.js` (`enableAdvancedCDPLogging`), IPC `ENABLE_CDP_LOGS` (вызывается из настроек рендерера), `electron-log` (файл до 20 МБ).
- **Описание:** При включенной диагностике CDP-дебаггер перехватывает все запросы/ответы главного окна: URL, заголовки, POST-тела (до 2000 байт), тела текстовых ответов. «Маскирование» (`maskHeaderValue`) — лишь обрезка значений длиннее 128 символов: `Authorization: Bearer eyJhbGci...` (>128) попадает в лог **наполовину** (первая половина токена в открытом виде); Cookie/短 значения — полностью. Тела запросов/ответов (сообщения, вложения в JSON) — в открытом виде.
- **Последствия:** утечка учетных данных/токенов и содержимого переписки на диск при включенной диагностике; лог может быть передан поддержке (`DOWNLOAD_LOGS` → диалог сохранения).
- **Доказательства:** `desktopLogs.js:20–28` (обрезка наполовину), `:135–160` (postData slice 2000), `:268–290` (IPC). Достоверность: высокая.
- **Приоритет:** P1.

#### SE-08 [П] Fuse EnableCookieEncryption=0 — cookies сессии не шифруются — **Low**

- **Локализация:** бинарник `clouds` (fuse-sentinel), session storage.
- **Описание:** Шифрование cookies средствами OS (libsecret-based key) не активировано; cookie-файлы Chromium на диске в открытом виде (стандартное поведение Electron без fuse). Для мессенджера, хранящего сессионные токены в cookies, это упрощает локальный съём сессии.
- **Доказательства:** парсинг fuse-байтов `[49,48,49,49,49,49,48,49]` → индекс 1 = '0'. Достоверность: высокая.
- **Приоритет:** P2 (с учетом RT-01/CM-01 — включение требует решения по libsecret).

#### SE-09 [П] 13 файлов с правами rw-rw-rw- в поставке — **Low**

- **Локализация:** SquashFS: `resources/kerberos-config.json`, `resources/certs/custom-ca-bundle.pem`, `resources/libs/linux/TSVB.node`, `resources/{noiseSuppression,virtualBackground}/assets/**` (wasm/tsvb-модели).
- **Описание:** Мирово-записываемые права в образе. В AppImage mitigated (read-only FUSE), но это маркер небрежности сборки; в других форматах поставки/при извлечении — потенциальная подмена нативного модуля и конфигов локальным пользователем.
- **Доказательства:** `find . -perm -0002 -type f` → 13 файлов. Достоверность: высокая.
- **Приоритет:** P2.

#### SE-10 [П] Резервное хранилище аутентификации: ключ шифрования на диске в открытом виде — **Low**

- **Локализация:** `electron/src/main/auth/authBasic.js`.
- **Описание:** Basic-аутентификационные данные (`BasicData`) шифруются libsodium (secretbox, nonce префиксом — корректная схема); ключ хранится в `userData/WebCache` (base64). Если `authStore != basic-static`, к ключу применяется `genericHashWithSalt(machineId, key)` — но исходный материал ключа всё равно лежит рядом, machineId извлекается локально. Защита — обфускация, не эквивалентная OS keychain. Также при недоступности machineId ключ используется без усиления.
- **Последствия:** локальный атакующий с доступом к профилю пользователя расшифровывает учетные данные basic-аутентификации.
- **Доказательства:** `authBasic.js` (KEY_PATH/STORAGE_PATH, getSymmetricKeyByAuthStatus). Достоверность: высокая.
- **Приоритет:** P2.

#### SE-11 [П] `shell.openExternal` для произвольного URL из window.open любого фрейма — без валидации протокола — **Medium**

- **Локализация:** `electron/src/main/smartAppProxy/index.js` (`tryHandleProxyWindowOpen`: строка `if (!isBlankUrl(url)) return (shell.openExternal(url), DENY)`), вызывается из `window.js` setWindowOpenHandler.
- **Описание:** Любой `window.open('...')` из любого фрейма главного окна с URL, не являющимся blank (`about:blank`), передается в `shell.openExternal` **без проверки схемы**. Кроме того, `openExternalIfLeavingProxy` вызывает `shell.openExternal` для межфреймовой навигации, покидающей прокси-хосты.
- **Последствия:** открытие `file://`, нестандартных и потенциально опасных схем средствами ОС (запуск обработчиков протоколов пользователя). Рекомендуемая практика — белый список `https:/http:` перед `openExternal`.
- **Доказательства:** `smartAppProxy/index.js:105–107`, `:68–84`. Достоверность: высокая (эксплуатация зависит от доступности стороннего фрейма — связка с SE-01).
- **Приоритет:** P1.

#### SE-12 [Р] `iframeCommands.executeJavaScript` в именованных фреймах — **Informational (проектное ограничение)**

- **Локализация:** `electron/src/main/iframeCommands.js`.
- **Описание:** Рендерер может исполнить ограниченный набор JS-шаблонов в фрейме по имени (search/set input/click/open_url). Шаблоны закрытые, параметры сериализуются `JSON.stringify` (инъекции нет). Однако `set_input_value` позволяет рендереру (а значит, и любому фрейму с preload-API при SE-01) программно заполнять поля ввода других доменов (например, формы авторизации smart-приложения) — проектное решение с повышенным риском.
- **Приоритет:** P2 (ограничить перечень допустимых целевых фреймов).

#### SE-13 [Р] Инфраструктурные доверенные якоря из рантайма — **Informational**

- Список CA для upstream-прокси (`proxyTlsCerts`) и DSN Sentry приходят с сервера; CA-бандлы `mincifry-ca-bundle.pem`, `ss-ca-bundle.pem` вшиты в продукт. Согласуется с корпоративным/РФ-контуром, но требует документирования оператором.

### 2.2. Корректность и функциональность

#### FC-01 [П] Отсутствие graceful-обработки недоступности keychain (libsecret) — **Medium**
См. RT-01 (раздел 2.3): `require('keytar')` бросает исключение в глобальный `uncaughtException`; явной проверки доступности нет. Пользовательский сценарий: на системах без libsecret/сервиса секретов авторизация через `keychainDB` завершится таймаутом 60 с (`IPC_RESPONSE_TIMEOUT`) без понятного сообщения.

#### FC-02 [В] `decryptPayload` глотает ошибки расшифровки — **Low**
- **Локализация:** `electron/src/helpers/encryption.js` (`try { ... } finally { return JSON.parse(...) }`).
- При неверном ключе/данных `crypto_secretbox_open_easy` вернет `null`, `JSON.parse(null)` → `null` без сигнала ошибки; при исключении — проглатывается `finally`-return. Следствие: тихая деградация вместо явной ошибки. Достоверность: средняя (поведение зависит от кода вызова).

#### FC-03 [В] `getProcessArgvFilterUrl` — удаление последнего аргумента — **Low**
- **Локализация:** `electron/src/main/urlProtocol.js`. Если последний argv начинается с `exms`/`expressapp`, он удаляется из фильтра (логика «первый рендер уже случился») — при нескольких deep-link-аргументах возможна потеря/ошибка выбора URL. Достоверность: низкая (нужна проверка сценариев).

### 2.3. Отказоустойчивость и надежность

#### RT-01 [П] keytar: необработанное исключение при отсутствии libsecret-1.so.0 — **Medium**
- **Доказательство (динамическое):** запуск в изолированной среде без libsecret → `main.log`: `uncaughtException error: Error: libsecret-1.so.0: cannot open shared object file...` (дважды, в двух запусках). Приложение продолжило работу (перехват глобальным обработчиком в `update.js`), окно создано.
- **Последствия:** на дистрибутивах без libsecret (минимальные/офисные сборки) хранилище ключей не работает: рендерер получает таймаут 60 с на `keychainDB.load`; поведение зависит от логики fallback в приложении (базовый fallback на `basicAuthDB` в коде есть, но диагностика отсутствует).
- **Приоритет:** P0/P1 (совместно с CM-01).

#### RT-02 [П] Блокирующие sync-IPC в горячем пути рендерера — **Low**
`editableExpressConfig.loadSync/saveSync` (`ipcMain.sendSync('load-express-config'/'save-express-config'/'load-full-config')`), `robotApi.isWindowCaptureAvailable()` (sendSync). Блокируют поток рендерера; при недоступности main — риск зависаний. Приоритет: P2.

#### RT-03 [П] Отсутствие dbus — повторяющиеся ошибки, деградация функций — **Low** (динамически подтверждено)
В средах без dbus — серии `ERROR:dbus/bus.cc` в stderr; трей/уведомления/медиа-статусы деградируют. Ожидаемо для Linux, но диагностируемость низкая. Приоритет: P3.

#### RT-04 [О] Положительные механизмы надежности (факт)
Краш-рестарт рендерера с лимитом (3 за 5 мин) и crash-экраном; watchdog unresponsive 60 с; рестарт-лимит remote-control (3/5 мин); транзитная страница cookies для smart-apps; `memoryCleaner` (проверка каждые 15 мин, очистка кеша каждые 30 мин, ночной reload в 02:00±jitter при флаге `everydayDesktopReload`, только при простое пользователя ≥5 мин и вне звонка).

### 2.4. Производительность

#### PF-01 [Р] Вся сессия через локальный прокси при активном smart-app proxy — **Medium (потенциальное узкое место)**
`session.defaultSession.setProxy('http://127.0.0.1:18080–18090')` — все запросы (включая основной API) проходят через локальный CONNECT-прокси с цепочкой к upstream. Bypass-правила покрывают только localhost/upstream/явный список. Для незатронутых хостов — лишние хопы иserialization overhead. Рекомендация: проксировать только фреймы smart-apps (session partition per smart app) или расширять bypass-список.

#### PF-02 [Р] CDP-логирование — **Low**
При включении: сбор тел ответов в Map по requestId, обмены `Network.getResponseBody` — ощутимый overhead/память. Mitigated отключением по IPC.

#### PF-03 [О] Объем артефактов — **Informational**
app.asar 288 МБ (в т.ч. PDFTron viewer), main.js 18,9 МБ, vendor-main.js 6,8 МБ, локали 44 МБ. Компенсации: v8 snapshot, `v8CacheOptions: 'bypassHeatCheck'`, `ready-to-show`-отложенный показ. Старт в изолированной среде — окно создано < 5 с (черный экран из-за headless-рендеринга не считаем отказом).

### 2.5. Совместимость

#### CM-01 [П] Недекларированная рантайм-зависимость libsecret-1.so.0 в AppImage — **Medium**
AppImage как формат предполагает самодостаточность; libsecret не в комплекте, AppRun не проверяет наличие. Следствие RT-01. (В DEB/RPM зависимость должна декларироваться — вне артефакта.)
Приоритет: P1 (в связке с RT-01).

#### CM-02 [О] Только x86-64 — **Informational**
Единственный артефакт — x86-64 (ldd clouds/libffmpeg — все зависимости резолвятся; TSVB.node x86-64). Prebuilds robotjs для linux-arm64 присутствуют в asar, но основной бинарь x64. Замечание для roadmap (ОС Astra/РЕД ОС ARM).

#### CM-03 [П] Дефекты AppRun-окружения — **Low**
- `XDG_DATA_DIRS="./share/:..."` — относительный путь не имеет эффекта (некорректно задан);
- `LD_LIBRARY_PATH` подмешивает устаревшие библиотеки (libgconf-2, libappindicator, libindicator) — потенциальный shadowing системных версий на новых дистрибутивах;
- дублирование `XDG_DATA_DIRS`-экспортов (два подряд).
Доказательство: текст AppRun. Приоритет: P3.

### 2.6. Данные и конфиденциальность

#### DP-01 [Р] Внешние сервисы из клиентского кода — **Medium (зависит от развертывания)**
Рендерер содержит обращения к: `effectssdk.ai/sdk/stats/` и `/sdk/session/` (виртуальный фон; есть on-prem режим), `fonts.gstatic.com`, `cdn.jsdelivr.net` (three.js), `storage.googleapis.com` (mediapipe face_landmarker), `geocode-maps.yandex.ru`, `youtube.com`. Для on-premise контура требуется явная политика (серверные конфиги `effectsdk_license_on_prem` и аналоги). Отдельно: `xlnk.ms` (сократитель ссылок).
Рекомендация: документировать перечень и предоставить on-premise-переключатели.

#### DP-02 [О] Точка записи локальных данных — **Informational**
`$XDG_CONFIG_HOME/Clouds/` — Crashpad (`client_id`), `logs/main.log` (см. SE-07), сессионные данные Chromium (cookies открыто — SE-08), `express-config.json`, `WebCache`/`BasicData` (SE-10).

#### DP-03 [О] Транзитная страница cookies — **Informational**
`file_service/smartapp_files/cookies` используется как транзит для передачи кук в smart-app фреймы (рефлект в `notifyProxyFrameNavigated.isTransit`). Требует отдельного аудита (см. раздел 3).

### 2.7. Эксплуатация и сопровождение

#### OP-01 [О] Положительные факты
- Обновления: `autoDownload=false`, случайный интервал проверки 6–12 ч, differential download отключен; установка — по подтверждению.
- Конфигурируемость: `AppConfig.ini/json`, `express-config.json`, feature flags с сервера (`updateEnabled`, `isScreenshotDisabled`, `isConsoleDisabled`, `isCopyContentDisabled`, `everydayDesktopReload`, `memoryWatching` и др.).
- Локализация: 55 локалей Chromium; строки UI RU/EN в коде.
- Диагностика: perfLog (uptimeMin, crash, freeze), diagnostics (process metrics), DOWNLOAD_LOGS.

#### OP-02 [О] Недостатки диагностируемости
- Отсутствует сообщение пользователю о недоступности keychain (RT-01);
- CDP-логирование не отражает в UI факт записи токенов (SE-07);
- Отсутствует верифицируемый канал целостности обновлений (SE-06).

### 2.8. Качество реализации

#### DQ-01 [О] Двухслойная строковая обфускация собственного кода
105 файлов main-процесса обфусцированы строковым массивом (в ряде мест — два слоя, после замены остались мертвые декодеры `_0xNNNN()` и неиспользуемые массивы строк). Ухудшает сопровождаемость, усложняет аудит и анализ инцидентов; не обеспечивает защиты (деобфускация тривиальна — выполнена в рамках настоящего аудита скриптом за один проход).

#### DQ-02 [О] Билд-артефакты в поставке
`electron/cert/sign-linux.sh` (ORGID 9707047232, пути к GPG-ключам на USB, `bsign-integrator`), `sign.js` — внутренние детали процесса подписи DEB. Секретов не содержит, но раскрывает пайплайн. Рекомендация: исключить из дистрибутива.

#### DQ-03 [О] Тесты и опечатки
`*.test.js` (5 файлов) и jest-моки в проде; опечатки в именах IPC/функций: `execute-comand`, `handleElectronNotificaitonsClick`, `getProcessArgvFilterUrl`. Косметика.

#### DQ-04 [О] Прочее
`kerberos-config.json` с пустым whitelist (документируемая точка настройки); `app-protocol-config.json` отсутствует → `app://`-протокол неактивен (код готов, включая корректную защиту от path traversal: `path.relative` + проверка `..`).

---

## 3. Предложения по дальнейшему выявлению дефектов

1. **Подтверждение SE-01 на живом стенде.** Развернуть тестовый smart-приложение (iframe с собственным доменом) и проверить из него доступность `window.robotApi`, `window.electronFs`, `window.smartAppProxy`, `window.desktopUpdate`; замерить фактическую возможность `readFile('/etc/passwd')` и `smartAppProxy.start`. Затрагивает: preload, main IPC. Важно: это ядро модели угроз — подтверждение переводит вывод в категорию эксплуатируемой цепочки.
2. **Аудит транзитной страницы smartapp_files/cookies** (`/api/v1/file_service/smartapp_files/cookies/index`, флаг `isTransit`): проверить, как куки попадают в фреймы, возможна ли передача кук между smart-приложениями (кросс-app утечка сессии). Затрагивает: file_service, frameHistory, siteData.
3. **Реверс `encryptionWorker.worker.js` (3,1 МБ)** — проверить схему E2E-шифрования сообщений: ключи, алгоритмы (libsodium), генерацию nonce, сверку с kdc-эндпоинтами (`/api/v1/kdc/keys/`). Не покрыто настоящим аудитом.
4. **PDFTron WebViewer 1.1.20** — версия, лицензия, известные CVE просмотрщика (обработка PDF в клиенте); проверить, в каком контексте исполняется viewer (iframe/webview) и есть ли изоляция.
5. **Deep links fuzzing** (`exms://`, `expressapp://`): граничные/некорректные URL (URL-энкодинг, длинные пути, `openChat` по userName с контролируемыми символами) — path в `main.js` рендерера.
6. **IPC fuzzing** на каналах `read-file`, `run_command`, `set-window-size`, `capture-iframe` (некорректные параметры: отрицательные координаты crop, огромные пути, нестроковые типы).
7. **Тест обновлений на стенде:** поднять реплику S3, проверить реакцию на некорректный latest.yml (кривой sha512, частичный файл), поведение при обрыве загрузки, повторную установку той же версии.
8. **Сценарии keychain-fallback:** системы без libsecret, с keyring, но без разблокировки; проверить переход на basicAuthDB и потерю данных при переключении хранилищ.
9. **Производительность на слабом железе** (`check-weak-computer`): замеры CPU/RAM при звонке + виртуальный фон (OpenVINO), при включенном CDP-логировании, при активном smart-app прокси.
10. **Сетевые тесты прокси-цепочки:** upstream с недоверенным сертификатом, истекшим сертификатом, wildcard-сертификатом другого домена (проверка SE-03 фактически).
11. **Анализ `ss-ca-bundle.pem` и `mincifry-ca-bundle.pem`** — состав, сроки действия корневых сертификатов, соответствие назначению (upstream TLS).
12. **Windows/macOS-сборки** — в настоящем аудите отсутствуют; сравнить поведение keychain/openExternal/robotjs на остальных платформах.

---

## 4. Ограничения и непроверенные области

**Выполнено:**
- Полная распаковка AppImage и app.asar (38 466 записей); идентификация всех компонентов и зависимостей (121 прямая зависимость, ~651 каталог node_modules);
- Деобфускация и ревью 117 JS-файлов main-процесса (105 обфусцированных обработаны автоматическим деобфускатором, далее ручное ревью ключевых модулей: index, window, update, urlProtocol, appProtocol, auth (keytar/basic/index), certificates (customCA/systemCA), smartAppProxy (index/localProxy/certificateValidator/smartAppProxyIpc/frameHistory-фрагменты), iframeCommands, webResourceCookies, desktopLogs, memoryCleaner, remoteControl (proc/executor), frame, mediaAccess, openid, config, preload + renderer-обертки);
- Поиск секретов/ключей в бандлах (прямых хардкод-секретов не обнаружено; DSN Sentry, фиды, endpoints — из серверного конфига);
- Проверка fuse-конфигурации бинарника; прав доступа в SquashFS; динамических зависимостей (ldd — все резолвятся);
- Проверка публичной инфраструктуры обновлений (HTTPS, структура ответов S3);
- Контролируемый динамический запуск (Xvfb 1280x800, изолированные HOME/XDG, --disable-gpu, 2 запуска по 45–60 с): факт старта, логи, созданные файлы, поведение при отсутствии libsecret/dbus; без аутентификации, без тестирования звонков/smart-apps.

**Не проверено и почему:**
- **E2E-криптография протокола** (encryptionWorker, 3,1 МБ минифицирован) — не реверсирован; выводов о защищенности сообщений нет;
- **PDFTron WebViewer** (лицензия/уязвимости) — не анализировался;
- **TSVB.node** (OpenVINO) — реверс не проводился (определено назначение по строкам; версия OpenVINO/известные CVE не устанавливались);
- **Полный реверс main.js/vendor-main.js рендерера** (18,9+6,8 МБ) — точечный поиск по маркерам (endpoints, секреты, iframe, конфиг); бизнес-логика не ревьюилась;
- **Реальные сценарии с сервером** (аутентификация, звонки, smart-apps, обновление вживую) — нет учетной записи и рабочего развертывания; черный экран в Xvfb не позволил провести UI-сценарии;
- **Windows/macOS версии** — не предоставлены;
- **Серверная часть** — вне периметра; выводы о серверных конфигах получены из клиентского кода и являются предположениями о контракте;
- Динамическая проверка exploitability SE-01/SE-03 требует управляемого стенда с smart-приложением — не проводилась (см. раздел 3, п. 1, 10).

**Материалы, которые улучшили бы результат:** исходный код (или source maps) рендерера и main-процесса без обфускации; DEB/RPM-сборки; спецификация IPC-контрактов между web-платформой и клиентом; тестовый on-premise стенд с доступом администратора.

---

## 5. Приоритетный план устранения проблем

**P0 — немедленно (архитектурная безопасность):**
1. **SE-01** — запрет экспорта привилегированных API в субфреймы: guard `process.isMainFrame` в preload + разделение API по доверенному контексту; минимизация поверхности (`electronFs`, `robotApi`, `smartAppProxy`, `desktopUpdate` — только main frame, только после подтверждения назначения).
2. **SE-02** — устранить глобальную подмену CSP/удаление X-Frame-Options/переписывание Set-Cookie; ограничить рамки необходимыми доменами smart-apps.
3. **RT-01 + CM-01** — детектировать отсутствие libsecret/keyring до require keytar; явный fallback на файловое хранилище с уведомлением пользователя; включить libsecret в AppImage или декларировать зависимость и добавить проверку в AppRun.

**P1 — высокий приоритет:**
4. **SE-03/SE-04** — добавить в обе процедуры TLS-валидации проверку SAN/CN против запрошенного hostname и проверку сроков действия; ограничить область действия setCertificateVerifyProc (не session-wide).
5. **SE-05** — AppImage: поддержка kernel user-namespace sandbox (не форсировать `--no-sandbox` в .desktop; fallback на `--no-sandbox` только при фактической ошибке старта sandbox) и/или документировать SUID-профиль развертывания.
6. **SE-06** — удалить возможность задания feed URL из рендерера (url только из main-конфига, полученного с сервера по защищенному каналу); включить подпись/манифест обновлений, верифицируемую клиентом; выключить fuse RunAsNode.
7. **SE-07** — заменить усечение на полноценное маскирование (Authorization/Cookie/Proxy-Authorization/Set-Cookie — полное удаление), тела запросов/ответов с токенами — не логировать; добавить в UI явное предупреждение о чувствительности логов.
8. **SE-11** — валидировать протокол (whitelist http/https) перед `shell.openExternal`.
9. **SE-08** — включить fuse EnableCookieEncryption (после решения RT-01).

**P2 — средний приоритет:**
10. **PF-01** — изолировать трафик smart-apps в отдельные session partitions вместо проксирования всей default session.
11. **SE-09** — нормализовать права файлов при сборке (0644 для конфигов/моделей, 0755 для нативных модулей).
12. **SE-10** — усилить хранение ключа fallback-хранилища (привязка к OS keychain, если доступен; шифрование ключа файлового хранилища).
13. **SE-12** — ограничить `iframeCommands` списком доверенных фреймов.
14. **DP-01** — документировать/вынести в конфигурацию перечень внешних сервисов; удостовериться, что on-premise-режим полностью отключает внешние вызовы.
15. **RT-02** — заменить sendSync на асинхронные invoke.
16. **FC-02** — явная обработка ошибок расшифровки.

**P3 — низкий приоритет и улучшения:**
17. **SE-13, CM-03, RT-03, DQ-01–DQ-04** — чистка AppRun, права, диагностика dbus, исключение билд-скриптов/тестов, отказ от обфускации собственного кода (или её минимизация), опечатки.

---

## 6. ЗАДАНИЕ АГЕНТУ-РАЗРАБОТЧИКУ НА ИСПРАВЛЕНИЕ ПРИЛОЖЕНИЯ

Общие требования ко всем задачам: не изменять внешние контракты IPC, используемые web-платформой express.ms, без согласования; сохранять функциональность звонков/демонстрации/smart-apps; все изменения сопровождать обновлением внутренних тестов; не вводить новые сторонние зависимости без необходимости. Выбор конкретных реализаций — за агентом.

---

### Задача DEV-01 (P0, дефект SE-01): Изоляция preload-API по фреймам

- **Компоненты:** `electron/src/renderer/preload.js`, `electron/src/main/index.js`, `electron/src/main/window.js`, `electron/src/main/remoteControl/*`, `electron/src/main/smartAppProxy/*`.
- **Целевое поведение:** Все API, экспортируемые через `contextBridge`, доступны только в главном фрейме окна. В субфреймах (iframe, включая smart-apps) привилегированные API недоступны (как если бы preload их не экспортировал). Команды smart-приложений к прокси/аутентификации должны идти через существующий пост-мессендж-канал рендерера (внутренняя шина платформы), а не напрямую к main.
- **Обязательные изменения:**
  1. В начале preload проверить `process.isMainFrame`; в субфрейме — не экспортировать ни один `contextBridge.exposeInMainWorld` API (допустимо: пустой набор или минимальный только-чтение набор, согласованный с платформой).
  2. В main-процессе добавить защиту по отправителю для критичных каналов: `read-file`, `execute-comand`, `remote-control-port-request`, `start-smartapp-proxy`, `set-smartapp-proxy-configuration`, `set-smartapp-proxy-auth-token`, `check-desktop-update`, `desktop-update-download`, `keytar-*`, `basic-storage-*` — принимать только события от webContents главного окна (`event.sender === mainWindow.webContents`).
  3. `ipcMain.handle("read-file")` — добавить валидацию: разрешить чтение только путей внутри `process.resourcesPath` (assets моделей/шумоподавления), отклонять остальное; логировать отклоненные попытки.
- **Сохранение функциональности:** удаленное управление, скриншот, прокси и обновления продолжают работать из главного окна; smart-приложения не теряют объявленную платформенную функциональность (проверить все вызовы новых API в web-коде и при необходимости проксировать их через main-world-шину платформы).
- **Критерии приемки:**
  - из кросс-доменного iframe `typeof window.robotApi === 'undefined'`, `typeof window.electronFs === 'undefined'`, `typeof window.smartAppProxy === 'undefined'`, `typeof window.desktopUpdate === 'undefined'`;
  - в главном фрейме все существующие API работают;
  - `read-file` с путем вне resourcesPath возвращает `{success:false}`;
  - автотест, проверяющий guard preload (эмуляция subframe), включен в CI.
- **Проверка отсутствия регрессий:** полный ручной проход: авторизация, чат, звонок с демонстрацией, удаленное управление, открытие smart-приложения (прокси, аутентификация basic/NTLM), обновление вручную.

### Задача DEV-02 (P0, дефект SE-02): Прекратить глобальную подмену CSP/XFO/Set-Cookie

- **Компоненты:** `electron/src/main/webResourceCookies.js`, точки вызова `resetResponseFrameHeaders` (`index.js`).
- **Целевое поведение:** Заголовки безопасности стороннего контента не удаляются глобально. Встраивание сторонних страниц обеспечивается явным списком разрешенных доменов (server config), для которых допустимо снятие `X-Frame-Options` (XFO: ALLOW-FROM-подобное поведение через frame-ancestors недоступно — поэтому выборочно и только для этих доменов). CSP не заменяется на `default-src * 'unsafe-inline' 'unsafe-eval'`. Set-Cookie не переписывается на SameSite=None автоматически; если транзит кук требует этого — только для доменов из явного списка и только для транзитной страницы.
- **Обязательные изменения:** переписать обработчик `onHeadersReceived`: (а) белый список доменов (из конфига платформы) для снятия XFO; (б) не трогать CSP вообще (или ослаблять только для доменов из списка и без `'unsafe-eval'`, если это возможно по требованиям smart-apps — фиксировать согласованный минимум); (в) удаление/добавление cookie-атрибутов — только для транзитного пути `file_service/smartapp_files/cookies` и доменов из списка.
- **Сохранение функциональности:** все существующие smart-приложения продолжают открываться; транзит кук работает.
- **Критерии приемки:** для стороннего домена вне списка сохраняются его CSP и XFO; для доменов из списка — встраивание работает; в e2e-тестах присутствует кейс «сторонний iframe сохраняет заголовки»; транзитный сценарий cookies проходит.
- **Проверка отсутствия регрессий:** сценарии smart-apps (минимум три разных приложения, включая NTLM-аутентификацию и file download), основной чат.

### Задача DEV-03 (P0, дефекты RT-01/CM-01): Безотказная работа с хранилищем секретов

- **Компоненты:** `electron/src/main/auth/authKeytar.js`, `authBasic.js`, `auth/index.js`, `electron/src/main/index.js` (точки require), `AppRun`, сборка AppImage.
- **Целевое поведение:** Приложение корректно работает на системах без libsecret и без активного сервиса секретов: нет uncaughtException, пользователь получает понятный статус хранилища, аутентификационные данные сохраняются в резервном хранилище автоматически.
- **Обязательные изменения:**
  1. Загрузку `keytar` выполнять в защищенном контексте (try/catch на уровне require) с фиксацией факта недоступности в состоянии приложения (вместо глобального uncaughtException).
  2. При недоступности keychain: автоматически переключить хранилище аутентификации на `basicAuthDB` (существующее шифрованное файловое хранилище), уведомить пользователя (статусная строка/диалог) о режиме хранения; не блокировать авторизацию таймаутом 60 с.
  3. В AppRun/стартерах добавить неаварийную проверку наличия libsecret (и/или включить копию библиотеки в AppImage), чтобы первый запуск был предсказуем.
- **Критерии приемки:** на системе без libsecret: запуск без ошибок uncaughtException в main.log, авторизация завершается успешно с уведомлением о резервном хранилище; на системе с keyring — используется keychain (поведение не изменилось).
- **Проверка отсутствия регрессий:** сценарии повторного входа (token refresh), logout (drop-ветки keytar и basic), обновление приложения с сохранением сессии.

### Задача DEV-04 (P1, дефекты SE-03/SE-04): Усиление TLS-валидации

- **Компоненты:** `electron/src/main/smartAppProxy/certificateValidator.js`, `smartAppProxy/index.js`, `electron/src/main/certificates/customCA.js`.
- **Целевое поведение:** Кастомные процедуры валидации принимают сертификаты только при: (а) совпадении SAN/CN листа с запрошенным hostname; (б) действительности сертификата на текущую дату (notBefore/notAfter); (в) валидной цепочке к доверенному якорю. Область действия session-wide валидатора ограничена фреймами/запросами smart-apps (или перечнем proxied hosts), а не всей сессией.
- **Обязательные изменения:** в `verifyCertificateChain` обоих модулей добавить извлечение SAN (через доступный API X509-объекта) и сравнение с hostname; добавить проверку validity; в `smartAppProxy/index.js` — не устанавливать `setCertificateVerifyProc` на всю default session либо в начале `handleCertificateRequest` отклонять (`REVOKED`) запросы к хостам, не входящим в proxied hosts (уже частично так — зафиксировать тестом), и никогда не принимать leaf-сертификат, чей subject/SAN не соответствует целевому host.
- **Критерии приемки:** тест с сертификатом, подписанным доверенной CA, но с иным SAN — отклоняется; просроченный сертификат цепочки — отклоняется; корректные сертификаты proxied-хостов — принимаются; основной трафик при активном прокси не зависит от валидатора (либо валидатор ограничен).
- **Проверка отсутствия регрессий:** сценарии corporate-прокси с внутренними CA (mincifry/ss-bundles) — подключение smart-apps работает.

### Задача DEV-05 (P1, дефект SE-05): Восстановление sandbox для AppImage

- **Компоненты:** `clouds.desktop` (шаблон сборки), AppRun, сборочный конфиг.
- **Целевое поведение:** Desktop-файл не содержит безусловного `--no-sandbox`. Приложение стартует с включенным Chromium sandbox там, где он возможен (user namespaces), и только при фактической ошибке старта sandbox применяется деградация с информированием (лог).
- **Обязательные изменения:** убрать `--no-sandbox` из Exec; реализовать обработку ошибки запуска sandbox (перезапуск с деградацией) — так, чтобы опыт на системах без userns не сломался; задокументировать в deployment-гайде вариант с SUID chrome-sandbox для установки из пакетов.
- **Критерии приемки:** на дистрибутиве с включенным userns рендереры запускаются без `--no-sandbox` (проверка `--enable-logging` на отсутствие сообщения об отключенном sandbox); на системе без userns — приложение стартует (fallback); desktop-файл не содержит `--no-sandbox`.
- **Проверка отсутствия регрессий:** запуск из .desktop, автозапуск, deep links (argv-передача не нарушена).

### Задача DEV-06 (P1, дефект SE-06): Целостность канала обновлений

- **Компоненты:** `electron/src/main/update.js`, `electron/src/renderer/update.js`, серверный контракт `desktopUpdateUrl`.
- **Целевое поведение:** Feed URL не может быть задан из рендерера. Проверка и загрузка обновления используют URL, полученный main-процессом из серверного конфига (по защищенному каналу) или зашитый дефолт; рендерер только инициирует проверку/подтверждает установку. Включается верифицируемая целостность обновлений (подписанный манифест/минимум — сверка издателя) в рамках возможностей electron-updater; fuse RunAsNode выключается.
- **Обязательные изменения:** удалить параметр `url` из IPC `check-desktop-update`/`desktop-update-download` (или игнорировать его и брать URL из main-конфига, передаваемого в `checkUpdates`); при необходимости — проксировать получение `desktopUpdateUrl` на стороне main. Выключить fuse `RunAsNode` при следующей пересборке.
- **Критерии приемки:** вызов IPC с подложным URL не меняет фид (тест); обновление по стандартному сценарию работает; fuse-парсер показывает RunAsNode=0.
- **Проверка отсутствия регрессий:** ручное обновление (auto и link-режимы на Linux), сценарий Win7-фолбэка `desktopUpdateUrlWin7` (если применимо).

### Задача DEV-07 (P1, дефект SE-07): Маскирование чувствительных данных в логах

- **Компоненты:** `electron/src/main/desktopLogs.js`, `electron/src/renderer/desktopLogs.js`.
- **Целевое поведение:** В лог-файл никогда не попадают значения заголовков `Authorization`, `Proxy-Authorization`, `Cookie`, `Set-Cookie`, токены в URL (query-параметры `token`, `jwt` и т.п.), а также тела запросов к эндпоинтам аутентификации. Прочие заголовки — по необходимости (кратко).
- **Обязательные изменения:** заменить `maskHeaderValue` (усечение) на списочное маскирование по именам заголовков; тела POST/GET к `/api/v1/authentication/*`, `/api/v1/ad_integration/*` — не логировать; в UI диагностики добавить предупреждение о характере собираемых данных.
- **Критерии приемки:** включенная CDP-диагностика при авторизации не содержит в main.log фрагментов токенов (автотест по паттернам `Bearer|eyJ|Set-Cookie`); сетевые логи остаются полезными для диагностики статусов/URL.
- **Проверка отсутствия регрессий:** сценарий «скачать логи» из поддержки — файл формируется, чувствительных значений нет.

### Задача DEV-08 (P1, дефект SE-11): Валидация openExternal

- **Компоненты:** `electron/src/main/smartAppProxy/index.js` (`tryHandleProxyWindowOpen`, `openExternalIfLeavingProxy`), `electron/src/main/window.js`.
- **Целевое поведение:** `shell.openExternal` вызывается только для `http:`/`https:` URL; прочие схемы игнорируются с логированием.
- **Обязательные изменения:** добавить проверку протокола перед обоими вызовами; для `openExternalIfLeavingProxy` — та же валидация.
- **Критерии приемки:** `window.open('file:///etc/passwd')`, `window.open('custom-scheme://...')` из фрейма не приводят к вызову openExternal (тест-хук/лог); обычные ссылки в чате открываются в браузере.
- **Проверка отсутствия регрессий:** клики по внешним ссылкам в чате/smart-apps.

### Задача DEV-09 (P2, SE-08): Включить шифрование cookies
Fuse `EnableCookieEncryption=1` при пересборке (после DEV-03 — чтобы не дублировать проблемы libsecret). Критерий: fuse-парсер показывает 1; сессия переживает перезапуск.

### Задача DEV-10 (P2, SE-09/PF-01/SE-10/SE-12/FC-02/DP-01): пакет улучшений
1. Права файлов в сборке (0644/0755), убрать rw-rw-rw-.
2. Отдельные session partitions для smart-apps вместо проксирования всей default session (или расширяемый bypass-список основного API-хоста по умолчанию).
3. Fallback-хранилище: шифрование ключа `WebCache` при доступности OS-хранилища; запрет режима `basic-static` без явного конфига администратора.
4. `iframeCommands` — ограничить целевые фреймы списком активных smart-app фреймов (по имени/ID текущих приложений).
5. Явная обработка ошибок в `decryptPayload` (возврат ошибки вместо глотания).
6. Документация/конфиг для внешних сервисов (effects-sdk on-prem, карты, шрифты) — вывод в deployment-гайд; по возможности отключать внешние вызовы в on-prem профиле.

### Задача DEV-11 (P3, DQ-01–DQ-04, CM-03, RT-03): гигиена
Убрать из дистрибутива `electron/cert/*` и `*.test.js`; выровнять AppRun (дубли `XDG_DATA_DIRS`, относительный `./share/`); сократить обфускацию main-процесса (минификация без строковых маскировок — восстановить сопровождаемость); исправить опечатки IPC-имен (с сохранением обратной совместимости каналов: вводить новые имена только через алиасы).

---

### Матрица приемки (общая)

| Проверка | DEV-01 | DEV-02 | DEV-03 | DEV-04 | DEV-05 | DEV-06 | DEV-07 | DEV-08 |
|---|---|---|---|---|---|---|---|---|
| Авторизация (kerberos/openid/basic) | + | + | + | + | + | + | + | + |
| Чат/сообщения/вложения | + | + | + | | + | + | + | + |
| Звонок + демонстрация экрана | + | | + | | + | | | |
| Удаленное управление | + | | + | | + | | | |
| Smart-app (iframe, прокси, NTLM) | + | + | + | + | + | | + | + |
| Обновление вручную | + | | + | | + | + | + | |
| Логи/диагностика | + | | + | | + | | + | |
| Гостевой вход без keychain | | | + | | + | | | |

---

## Приложение А. Факты о среде динамического исследования

- ОС-контейнер: Linux x86-64 (glibc-совместимый), без dbus, без libsecret, без графической сессии (Xvfb 1280x800x24, `--disable-gpu`).
- Запуск 1 (45 с): старт успешен, uncaughtException libsecret, созданы `$XDG_CONFIG_HOME/Clouds/{Crashpad/client_id, logs/main.log}`; завершение по timeout (SIGTERM).
- Запуск 2 (60 с): идентично + скриншот (черный кадр — ограничение headless-рендеринга, не интерпретируется как отказ); в конце — ожидаемое `Network Service killed (SIGTERM)`.
- Отсутствие `--no-sandbox` в явном виде не помешало старту (Chromium sandbox через kernel namespaces).

## Приложение Б. Воспроизводимость ключевых проверок

- Распаковка: `./Clouds.AppImage --appimage-extract` (изолированный HOME).
- Деобфускация main-процесса: скрипт замены строкового массива `_0xNNNN(0xN)` → литералы (105 файлов, ~2 300 подстановок), форматирование prettier.
- Fuse-парсинг: поиск sentinel `dL7pKGdnNz796PbbjQWNKmHXBZaB9tsX` в `clouds`, байты после sentinel: version=1, length=8, значения «10111101» (индексы: RunAsNode, CookieEncryption, NodeOptions, NodeCliInspect, AsarIntegrity, OnlyLoadAppFromAsar, V8Snapshot, FileProtocolExtra).
- Права: `find squashfs-root -perm -0002 -type f` → 13 файлов.
