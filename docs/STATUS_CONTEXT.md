# Статус проєкту та план робіт

Оновлено: 2026-06-02

Поточна версія збірки: **1.5** (`VERSION`, узгоджено з `package.json` **1.5.0**).

## Поточний стан (2026-12-14)

- **Персистентне логування push.** Реєстр `logs/push_send.ndjson` (NDJSON, запис на кожен `/api/push/send`), переживає рестарт (на відміну від `bot.log`), size-cap 20 МБ. Пише `X-Request-Id` (від ГОІ) ↔ `waId` (GOWS key.id 3EB0…, збирається у send-враперах через `opts.capture`) ↔ резолвлений chatId; `req_id`/`wa_id` також **повертаються у відповіді** push API (зворотно сумісно). Трасування end-to-end: req_id → key.id → ack. Привід: діагностика «втрати не пересилаються» (виявилось view-side, усе доставлено ack=2) без слідів для звірки. Деталі — CHANGELOG 2026-12-14.
- **(2026-12-14) Акаунт-сайд блок аплоаду медіа WhatsApp** (окремо, НЕ ця зміна): `sendImage` падав глобально (`upload failed 503`) — підтверджено, зображення не йшли і з телефона/WhatsApp Web; текст працював. Не бот. Моніторинг `media_recovery_monitor.sh` (cron `*/10`) повідомить у «ГОІ debug» коли відновиться. Деталі — памʼять wa-delivery-monitor.

## Поточний стан (2026-12-07)

- **Push API: опційний токен** `PUSH_API_TOKEN` (`X-Push-Token`) — для браузерної кнопки з shepit.space (userscript). localhost(ГОІ) без токена, віддалено з токеном. Деталі — CHANGELOG 2026-12-07.
- **Автовідновлення Signal після ребуту.** Вимкнення світла → хост ребут → signal-cli-api піднімається, але акаунт не вантажиться (AccountCheckException, дані цілі) → Signal лежить до ручного рестарту. Додано `signal_recover.sh` + `@reboot` cron (grace + anti-burst кулдаун, ОДИН рестарт signal-cli-api). Поряд з `gows_boot_recover.sh`. Здоров'я Signal судити за bridge `/linked`, не за raw `/v1/accounts` (десинк).

## Поточний стан (2026-11-23)

- **Фікс каскаду push→ingest.** ГОІ пушив сирим номером `+380934886300` (LID-контакт) → бот слав на `@c.us` → 90с завис → блокував воркери ГОІ → ingest бота таймаутив («FastAPI POST failed» лавина). Фікс: `resolveWaChatId` (телефон/@c.us→@lid через check-exists, кеш) + короткий push-таймаут. Рестарт radio63 для негайного полегшення. Деталі — CHANGELOG 2026-11-23.

## Поточний стан (2026-11-21)

- **Моніторинг застою WA-інбаунду.** Інцидент: 149 учорашніх перехоплень висипало в «Перехоплення 63» о ~03:3x Київ (whatsmeow offline-queue тримав чат годинами, 503-реконект прорвав). Додано: (A) алерт stale-burst у «ГОІ debug» (нічого не дропається); (B) авто stop+start на тишу інбаунду >15хв. STARTING-stuck → stop+start. Деталі — CHANGELOG 2026-11-21. Корінь «вчасності» — зв'язок телефона акаунта (офлайн при вимкненнях світла).

## Поточний стан (2026-11-20)

- **Автовідновлення WA після ребуту/світла.** Вимкнення світла → GOWS зависає в STARTING (контейнер стартує до готовності DNS → whatsmeow backoff). Ремедій — WAHA session **stop+start** (не рестарт контейнера/сесії). Додано `gows_boot_recover.sh` + `@reboot` cron (DNS-wait → grace → stop+start). Деталі — CHANGELOG 2026-11-20, памʼять wa-hang-recovery.

## Поточний стан (2026-11-16)

- **Guard розміру БД GOWS.** Volume (дод. 13.11) дав побічку: `gows.db` розрослась до 6.9 ГБ — таблиця `gows_messages` (message-store WAHA, бот її не читає), переважно 3-річний history-backfill від перелінку. Новий `gows_db_guard.sh` (cron `22 3 * * *`): при >1 ГБ зупиняє контейнер, прунить gows_messages до 7 днів + VACUUM, стартує. Перший прохід: 6635→465 МБ, сесія піднялась без QR. Деталі — CHANGELOG 2026-11-16.

## Поточний стан (2026-11-13)

- **Апгрейд WAHA/GOWS 2026.8.2→2026.10.1 + volume.** ГОІ отримував 502 на пуші в групи з учасником у LID-форматі — баг whatsmeow 2026.8.2 (`failed to parse device from JID`). Перестворено контейнер `swbot-waha-gows` на 2026.10.1 з **persistent volume** `swbot-gows-sessions`→`/app/.sessions` (тепер апгрейди без QR), прибрано мертвий hook `:3099`, `--restart unless-stopped`. Зроблено QR-перелінк. Перевірено: WORKING, 0 LID-помилок, інбаунд ок. Деталі — CHANGELOG 2026-11-13. Відкат NOWEB (`swbot-waha` :3006) лишається.
- **Фікс пікера чатів WhatsApp (GOWS).** Після переходу на GOWS пікер джерел в автоматизаціях показував 0 чатів («Не підтягнуло чати Ватсапу»): `GET /api/{session}/groups` у GOWS віддає Go-ключі `JID`/`Name`, а парсер `getChatsSafe()` читав лише NOWEB-ключі `id`/`subject`. Додано фолбеки → деплой перевірено: `/api/messenger-chats?platform=whatsapp` повертає 28 груп і з `refresh`, і без. Деталі — CHANGELOG 2026-11-13.
- **Watchdog доповнено STARTING-stuck детекцією (13.11):** застрягла в STARTING сесія тепер ловиться (WA_STARTING_STUCK_SEC, деф. 180с) → авто-рестарт. Session-status тригер тепер покриває FAILED/SCAN_QR/STARTING-stuck.

## Поточний стан (2026-11-04)

- **WhatsApp-рушій: GOWS (whatsmeow), прод з 04.11 ~17:40 UTC.** Мігрували з NOWEB (хронічні застої + FAILED-сесія + витік памʼяті). Бот указує на контейнер `swbot-waha-gows` (:3016, ключ `gowsshadow`); сесія WORKING. Паритет payload'ів = drop-in, код не змінювався. NOWEB-контейнер `swbot-waha` (:3006) лишається з **зупиненою** сесією як миттєвий відкат. Деталі/відкат — CHANGELOG 2026-11-04 + памʼять `whatsmeow-migration-plan`. **НЕ видаляти** `swbot-waha-gows` (без volume → втрата сесії).
- **Витік памʼяті NOWEB** спонукав додати `waha_mem_guard.sh` (cron :17, рестарт контейнера при >7GB) — тепер націлений на GOWS-контейнер (чи GOWS теж тече — спостерігаємо; Go, імовірно ні).
- **Watchdog доповнено (07-08.11):** sustained send-failure тригер (10/15хв) + прямий тригер за статусом сесії (FAILED→авто-рестарт, SCAN_QR→алерт на QR). Див. CHANGELOG 2026-11-07/08.

## Поточний стан (2026-10-29)

- **Watchdog: виправлено гейт застою (деплой 08:57 UTC 29.10).** Нічний застій 00:42–01:12 UTC (ack замерзли ~год, `sendsSinceAck`→74) НЕ було відновлено — гейт від 27.10 вимагав корелюючого провалу `sendText`, а мовчазний застій провалів не дає → 6 рестартів придушено, черга вивалилась батчем о ~09:36 Київ (затримка ~4.5 год). Фікс: рестарт на `failsInWindow ≥ 1` **АБО** `sendsSinceAck ≥ WA_DELIVERY_STALL_HARD_SENDS` (нова env, деф. 30). Деталі — CHANGELOG 2026-10-29. Стопгап до whatsmeow.
- **WAHA мем росте** (2.19 GiB за 2 доби аптайму) — корінь (нестабільний сокет Baileys) лишається; планова міграція на whatsmeow (пам'ять `whatsmeow_migration_plan`).

## Поточний стан (2026-10-26)

- **Моніторинг доставки WhatsApp — зроблено.** Причина «18-годинних» затримок: доставка стоїть у шарі WAHA/Baileys **після** пересилання SWBot (тому `delayMeter`, який міряє час пересилання, її не бачить). Додано детектор **застою ack-потоку**: тривога `ERROR 'WA OUTBOUND DELIVERY STALLED…'`, якщо ≥15 надсилань поспіль і жодного серверного `ack>=2` понад 30 хв (ack на NOWEB CORE спорадичний по-повідомленнєво, але в сукупності не пересихає — див. CHANGELOG 2026-10-26). Коли застій проллється — `WARN 'WA delivery was slow (finally acked)'` з реальною латентністю. ENV `WA_DELIVERY_*` у `.env`.
- **Watchdog авто-відновлення WAHA — зроблено (2026-10-26).** Два тригери → `POST /api/sessions/default/restart` (перевірено: відновлення сокета за **~5с**): (1) пачка провалів `sendText` ≥5/60с; (2) застій ack >30хв. Cooldown 15 хв (≤4/год). Ручний тригер `POST /api/admin/waha-recover`. ENV `WA_WATCHDOG*`. Тобто епізоди типу «18год затримки» та «retries exhausted» тепер **самолікуються** за секунди. Причина авто-рестарту бота о 17:29 UTC 26.10 (креш) з логів не відновлюється (лог обнулився) — покрито systemd auto-restart.
- **СТАН ГРУПИ «Перехоплення 63» (120363194806689869@g.us):** бота **прибрано** з групи (користувач — щоб зупинити «спам»), **усі 16 flows на паузі**. GOI (radio_63ombr) **далі пушить** у WA-групи через push-API (не через flows) — саме цей трафік зараз у вихідному потоці. Коли готово: повернути бота в групу + зняти паузу з потрібних flows.

## Поточний стан (2026-10-13)

- **Signal перейшов на новий акаунт `+380996905497`** («Virtue»). Старий `+380500641672` потрапив у throttle device-операцій (AccountCheckException при старті daemon; не бан — телефон працював), не піднімався ~добу. Залінкували новий акаунт по QR (`/v1/qrcodelink`), адміни додали його в 5 груп-джерел/отримувачів; flows матчаться автоматично (group-id незалежні від акаунта). Старий акаунт згодом **сам ожив** — тепер у `/v1/accounts` обидва, тож акаунт **закріплено**: `SIGNAL_ACCOUNT_NUMBER=+380996905497` у `.env` (міст `resolveAccount` інакше взяв би `accounts[0]`=старий). Деталі — пам'ять `signal_account_load_failure`.
- **Захист від серійних рестартів signal-cli:** `~/Desktop/signal_restart_guarded.sh` (відмовляє, якщо контейнер стартував <15 хв тому).
- **FastAPI-ретрай** додано (`FASTAPI_RETRIES`/`FASTAPI_RETRY_DELAY_MS`) — див. CHANGELOG 2026-10-13.
- **Міграція WhatsApp на WAHA NOWEB — у процесі (режим `hybrid`, обкатка):** через WA-Chromium (webjs) renderer тримав ~1 ядро 24/7 і зависав на медіа-надсиланні (60с, дроп картинок). Контейнер `swbot-waha:3006` (devlikeapro/waha, NOWEB) залінкований до `+380500641672`. `WA_ENGINE=hybrid` (у `.env`): webjs **приймає**, усі WA-надсилання йдуть **через WAHA** → дроп медіа усунено (forward'и `engine:"waha"`, текст 0.8с / картинка 1.3с). Shadow-паритет прийому з webjs 7/7. **Ще НЕ зроблено:** фінальний `waha`-cutover (WAHA приймає+надсилає, webjs off → ядро вільне) — TODO в CHANGELOG 2026-10-13 (guard'и 3272/3360/4617, webhook-forward, media-download з WAHA). Відкат hybrid→webjs миттєвий. План — `docs/WAHA_MIGRATION.md`, пам'ять `waha_migration`.

## Що вже зроблено

- Етап 1: базова інтеграція WhatsApp (QR, логін/логаут, reset сесії, SSE-лог).
- Етап 2: автоматизації з CRUD, мульти-джерела, пауза, дублювання.
- Етап 3: фільтри за текстом і частотами (`keywords` / `frequencies`) з підтримкою `*`.
- Етап 4: напрямок `WhatsApp -> WhatsApp`, пересилання тексту та зображень.
- Етап 5 (базово): платформи `sourcePlatform/targetPlatform` і маршрути між WhatsApp/Signal/FastAPI.
- Панель:
  - сторінка `Налаштування` (показ ID, лише групи),
  - вкладки в інтеграції: `Загальні`, `WhatsApp`, `Signal`,
  - вкладка `Signal` з кнопкою `Увійти (QR)` і локальною debug-консоллю.
- Інфраструктура Signal:
  - `docker-compose.signal.yml`,
  - `signal-bridge` (`/health`, `/chats`, `/messages`, `/send`, `/link`, `/linked`).
- Етап 6: **Push API** для зворотного напрямку ГОІ → чат **без автоматизації** — `GET /api/push/accounts`, `GET /api/push/chats`, `POST /api/push/send` (текст + зображення). Контракт: `docs/PUSH_API.md`. *(Старий підхід через flow з `sourcePlatform: 'http'` замінено на прямий API.)*
- Етап 7: надійність і операційні фічі:
  - Signal → WhatsApp пересилання вкладень (зображення).
  - Сторінка **Моніторинг** (зведення активності по платформах, кольори Signal/WA, UTC+3).
  - **Addon-система** в автоматизаціях: вимірювач затримки (`delayMeter`) і контроль пропущених повідомлень (`missingMessages`).
  - Незалежний start/stop WhatsApp і Signal; зміна WhatsApp-акаунта; watchdog зависань WA.
  - Надійність Chrome/Puppeteer (kill orphaned, graceful shutdown), захист від `ENOSPC`.
  - Адмін-ендпоінти для виправлення aliases в chat-directory (`/api/admin/chat-directory/:key/...`).

## Чотири напрямки сервісу (канонічна модель)

1. **Signal ↔ WhatsApp** (будь-який напрямок) — через автоматизації (`flows.json`, `sourcePlatform`/`targetPlatform`).
2. **Чат → ГОІ** (radio_63ombr / FastAPI RER) — через автоматизацію з `targetPlatform: fastapi` (`POST FASTAPI_URL`, див. `docs/FASTAPI_INGEST.md`).
3. **ГОІ → чат** (зворотній) — **без автоматизації**, через Push API (`POST /api/push/send`); контракт `docs/PUSH_API.md`.

## Що зроблено останнім (2026-06-02)

- Інструкція перезапуску Docker у панелі (підказка при проблемах підключення Signal) більше не захардкоджена: бекенд віддає `env` у `/api/state` (ОС + `projectDir` + команди), а UI (`applyDockerEnvToHint`) рендерить її під фактичну ОС/шлях сервера.
- Додано `reset_docker.sh` (корінь репо + `~/Desktop` на сервері) для ручного перезапуску Signal-контейнерів і бота.
- Зафіксовано: на сервері `ocheret-63` `sudo -n` для systemctl недоступне — перезапуск сервісу через `pkill -f "node index.cjs"` (systemd `Restart=always`).

## Що зроблено 2026-09-20

- **Форк Eonus21 — полагоджено 2 обходи** (об'єкти переїхали з `window.Store` у модулі): `getChatsSafe` → `WAWebCollections.Chat` (список чатів знову працює, ГОІ бачить групи); `downloadMediaSafe` → `WAWebDownloadManager.downloadManager` (медіа з WA завантажується). Fallback на `Store.*` збережено.
- **Аналітика 63:** справжній chat_id = `120363423068157733` (тепер видно в `/api/push/chats`); ГОІ пушив у застарілий `607691199`. Переобрати ціль — на боці radio63.
- **#3 (медіа В WA) — ВИРІШЕНО.** Корінь: форк spread-ить `__x_id` media-моделі у вихідний Msg → затирає MsgKey → `getValidatedSender()` падає (`"id property … undefined"`, WA Web 2.3000.x). Фікс: `delete message.__x_id;` у `Injected/Utils.js` форку, персистентно через `scripts/patch-wwebjs.cjs` (postinstall). Плюс ретрай `sendMediaWithRateLimit` на рідкісні зависання. Тест: картинка пішла `attempt:1`. Форк-патч на сервері в `node_modules` (bak: `Utils.js.bak_xid`).

## Що зроблено 2026-09-07

- **WhatsApp `ready` не спрацьовував** (WA Web 2.3000.x несумісний з `whatsapp-web.js` 1.34.6 — `getChat` undefined, Signal→WA 60% помилок, цикл session-stale→QR). Перевели `whatsapp-web.js` на форк `github:Eonus21/whatsapp-web.js#06ee466...` (v1.34.8) — той самий, що працює в SWApp. WA виходить у `ready`, пересилання відновлено.
- **Відкрита задача:** форк вантажить чати ліниво → `getChatsSafe()` повертає 0 груп (live-список WA у конструкторі автоматизацій порожній). Роутинг наявних flow працює. Треба адаптувати `getChatsSafe` під форк.

## Що зроблено 2026-07-27

- **Фікс списку WA-чатів** (`getChatsSafe()`): `client.getChats()` кидав `r` (broken Meta-серіалізація), тому нові WA-групи не з'являлись в панелі — віддавався старий кеш. Нова функція читає id+назву напряму зі `Store.Chat` через `pupPage.evaluate`, підключена в усі 4 місця виклику. Аналогічно до `downloadMediaSafe`.
- **Індикатор здоров'я WhatsApp** у Моніторингу: банер попереджає про "send-only" сесію (WA `ready`, але вхідних fromMe:false немає ≥15 хв) та про деградацію WA Web (≥5 збоїв prefetch "r"). Нові поля стану: `waLastIncomingAt`, `waChatsPrefetchErrors` (у `/api/state`). Причина — після relink WA-сесія іноді надсилає, але не приймає; лікується лише повним скидом `.wwebjs_auth` + новий QR.

## Що зроблено 2026-07-16

- **WA→Signal flows** («Перехоплення 63 W→S», «Батальйони 63 W→S»): усунуто HTTP 400 «Invalid identifier» — `signal-bridge/server.cjs` `/send` endpoint тепер re-encode-ує group ID з single-encoded назад у double-encoded (`Buffer.from(rawId).toString('base64')`), яким чекає signal-cli-api.
- **signal-cli 0.14.6 авто-патч через wrapper**: новий `signal-cli-api-patch/Dockerfile` замінює `/usr/bin/jsonrpc2-helper` wrapper-скриптом, який спочатку генерує supervisor конфіг оригінальним бінарником, а потім одразу патчить `command=` на 0.14.6 з `/cache`. Тепер `docker restart signal-cli-api` НЕ потребує ручного `restore_signal_patch.sh`.

## Що робимо зараз

> Примітка (2026-06-02): більшість пунктів нижче — це **вже впроваджена** робота над Signal-онбордингом і routing'ом (деталі та дати — у `docs/CHANGELOG.md`). Список лишається як довідка про поточну поведінку; активні відкриті задачі — у розділі «Що ще потрібно зробити».

- Стабілізуємо Signal onboarding через QR-link у панелі.
- Зафіксовано режим `bridge-first` для `POST /api/signal/link`: без автопереходу на `docker exec signal-cli link` за замовчуванням.
- Діагностика помилки на телефоні: `Неприйнятна відповідь від сервісу` (перевірка якості payload від `signal-bridge /link` і стану `signal-cli-api`).
- Додано перевірку `linked` стану акаунта через `signal-bridge /linked` та відображення в UI.
- Додано UI-попередження, якщо після показу QR прив'язка не завершується (`linked=false`) протягом 30 секунд.
- Для діагностики/стабілізації лінкування переведено `signal-cli-api` в `MODE=normal`.
- Для списків чатів увімкнено єдину опцію `only_groups` для WhatsApp + Signal (щоб уникати перевантаження контактами).
- Додано щохвилинний backend-дайджест активності (`Minute activity`) для контролю прогресу обробки повідомлень.
- У конфігурації flow зберігаються `sourceChatRefs[]`/`targetChatRef` (`id + name`), тому в модалці редагування назви вибраних чатів показуються одразу без очікування повного завантаження списків.
- Додатково виправлено UX модалки: вибрані чати рендеряться негайно при відкритті форми (до завершення `loadChats`), навіть коли Signal chat-list ще підтягується у фоні.
- Для Signal chat refresh (`/api/signal/chats/refresh`) збільшено таймаут завантаження списку чатів через `SIGNAL_CHATS_TIMEOUT_MS` (default 90000), щоб уникати помилок `timeout of 30000ms exceeded` на повільному bridge.
- У модалці створення/редагування automation після `Оновити` тепер показується явний підсумок (`Оновлення завершено: N чатів` / попередження про частковий успіх).
- Додано діагностику резолву Signal chat id: `GET /api/chats/debug-resolve?platform=signal&chatKey=...` (показує aliases, нормалізовані ключі та результат зіставлення з `signal-chats-cache.json`).
- У `Налаштування` додано блок `Безпека`: логін/пароль панелі можна змінювати з UI; нові креденшали зберігаються в `data/panel-auth.json` (пріоритет над `.env`).
- Сервіс запускає інтеграції автоматично: `startBot()` стартує при піднятті сервера, а для Signal (коли не linked) автоматично генерується QR для перелінкування.
- Додано персистентний кеш назв чатів (`data/chat-directory.json`) та фоновий prefetch чатів одразу після старту сервісу; automation UI будується з конфігурації без показу сирих довгих chat ID.
- Після прогріву chat-directory automation refs у `flows.json` автоматично збагачуються назвами чатів, тому старі записи поступово очищуються від технічних `group.*` назв без ручного редагування.
- Увімкнено авто-ремап Signal джерел: при зміні Signal ID після relink система намагається автоматично оновити `sourceChatIds` за назвами чатів із `chat-directory`, щоб уникати ручного перевибору в кожній automation.
- Стартова політика Signal переведена у безпечний режим: без автоперелінкування за замовчуванням, лише `linked`-перевірка з ретраями; новий QR запускається вручну.
- Структуру Signal-джерел у flow посилено до dual-id/aliases: для `sourceChatRefs` зберігаються `aliases[]`, а маршрутизація порівнює вхідні `chatCandidates` з alias-набором, що знижує ризик `no_flow_match` після relink/зміни формату Signal ID.
- Додано окремий Chat Directory layer (`src/chat-directory/chatDirectory.js`) із внутрішніми стабільними `chatKey` (`<platform>:chat:<id>`), щоб flow могли посилатися на чат не через сирі alias/UUID.
- Маршрутизація підтримує `sourceChatKey`: коли ключ присутній, збіг — через `findChatByMessage` (кандидати з повідомлення) і порівняння `entry.chatKey === flow.sourceChatKey`; логи `[ROUTING] matched by sourceChatKey` / `sourceChatKey mismatch`. Якщо ключа немає — fallback на старий alias-матчинг.
- Вхідні Signal/WhatsApp повідомлення тепер спочатку upsert-яться в chat-directory (оновлення `lastSeenAt`, `lastMessagePreview`, aliases), після чого проходять routing.
- Signal: upsert у chat-directory виконується одразу після `normalizeSignalMessages` (до routing); логи каталогу — `[CHAT-DIR] …` у консоль процесу.
- Chat-directory upsert ігнорує порожні/короткі/системні повідомлення та події старші за 24 год за `sentAt`, щоб не засмічувати каталог неактивними чатами.
- Тимчасово upsert у chat-directory лише для `platform === "signal"` (`SIGNAL_ONLY_UPSERT` у `chatDirectory.js`); skip-логи містять `platform`, `chatId`, `senderId`, прев’ю тексту та `textLength`.
- `GET /api/chats` за замовчуванням — список з **Chat Directory** для панелі (`resolvedName`, без aliases, окрім `debug=1`); `GET /api/chats?live=1` — колишній live-список (WA клієнт / Signal bridge) для мультивибору за `id`. Окремо: `GET /api/chat-directory/recent` (debug — aliases).
- Signal source picker: підпис у UI — **manualLabel** каталогу > збережена **назва з flow** (`sourceChatRefs[0].name`) > **resolvedName** API; збереження flow не затирає людську назву UUID-ом; за відсутності `manualLabel` у каталозі після збереження — **`setManualLabelIfEmpty`** для стабільного `/api/chats`; autocomplete з **`GET /api/chats?platform=signal`**, префіл без ключа — `resolve-source`.

## Що ще потрібно зробити

### Найближчі кроки

- Підтвердити E2E-лінкування в UI після `bridge-first` фіксу (сканування QR без fallback).
- Перевірити повний E2E для маршрутів:
  - `Signal -> WhatsApp`
  - `Signal -> Signal`
  - `Signal -> FastAPI`
  - `WhatsApp -> Signal`
- Уніфікувати статуси інтеграцій (WhatsApp + Signal) у загальному health-блоці.

### Технічний борг

- Додати явний endpoint перевірки Signal-авторизації (на кшталт `isLinked`).
- Додати retry/backoff для Signal polling при мережевих помилках.
- Додати окремий тестовий сценарій “no chats / account not linked”.

## Як швидко увійти в контекст

Читати в такому порядку:

1. `docs/STATUS_CONTEXT.md` (цей файл)
2. `docs/PROJECT.md`
3. `docs/CHANGELOG.md`
4. `index.cjs`
5. `public/index.html`
6. `docker-compose.signal.yml`
7. `signal-bridge/server.cjs`
8. `data/flows.json`

## Критичні змінні середовища

- Бот: `FASTAPI_URL`, `SOURCE_CHAT`, `TARGET_CHAT`, `SEND_PREFIX`, `PANEL_USER`, `PANEL_PASSWORD`
- Фільтри: `SOURCE_FILTER_KEYWORDS`, `SOURCE_FILTER_FREQUENCIES`
- Signal: `SIGNAL_API_URL`, `SIGNAL_POLL_MS`

## Готовність до демо (чекліст)

- `http://localhost:3001/api/state` відповідає `ok`.
- `http://localhost:3002/health` відповідає `ok`.
- В `Інтеграція -> Signal` видно актуальні записи в debug-консолі.
- `/chats` для потрібної платформи повертає не порожній список.
