# Журнал внесених правок

Формат записів: дата (ISO або зрозумілий текст), короткий опис, за потреби список файлів.

---

## 2026-11-13 — Інфра: апгрейд WAHA/GOWS 2026.8.2→2026.10.1 + persistent volume (фікс LID-send 500)

Інцидент: ГОІ отримував «Бот недоступний — месенджер не відповідає (502)» при пуші в деякі групи (напр. «Ліс Святі Гори»). Корінь — у рушії GOWS/whatsmeow 2026.8.2: `failed to parse device from JID: strconv.Atoi: parsing "<base64>": invalid syntax`. WhatsApp перевів частину учасників на **LID-адресацію** (приховані номери, base64-ідентифікатор пристрою), а старий whatsmeow парсив device-частину як число → кожна відправка в групу з таким учасником падала 500. ~85% трафіку йшло, але групи з «поганим» учасником — ні. Рестарт контейнера не лікував (зіпсований стан у сторі).

Виправлення (інфра, не код бота): перестворено контейнер `swbot-waha-gows` на образі `devlikeapro/waha:latest` = **2026.10.1** (GOWS, Core) зі свіжим whatsmeow. Додатково:
- **Persistent volume** `swbot-gows-sessions` → `/app/.sessions` (раніше тому не було → будь-яке перестворення = втрата сесії + QR). Тепер наступні апгрейди — без QR.
- Прибрано мертвий глобальний `WHATSAPP_HOOK_URL=http://172.17.0.1:3099` (залишок shadow-capture з 04.11) → усунуто постійні `ECONNREFUSED 3099` у логах. Інбаунд тепер лише через session-level вебхук `http://172.17.0.1:3001/api/waha/webhook` з `X-Webhook-Token`.
- `--restart unless-stopped` (було `no` — латентний ризик: краш = простій до ручного старту).

Перестворення = втрата старої (без-volume) сесії → зроблено **QR-перелінк** +380500641672. Перевірено після: сесія WORKING, self-send 201, **0 LID-помилок**, інбаунд-вебхук приймається ботом (HTTP 200, message.any+ack), WA connected=true, 3099-шум зник. `.env` бота (WAHA_API_URL :3016, ключ gowsshadow) не змінювався. Відкат-лівер NOWEB (`swbot-waha` :3006, сесія на диску) лишається.

---

## 2026-11-13 — Фікс: підбір чатів WhatsApp у пікері автоматизацій (GOWS)

Симптом: при створенні автоматизації список чатів-джерел WhatsApp був **порожній** (0 чатів) — «Не підтягнуло чати Ватсапу». Зʼявилося після переходу на WAHA **GOWS** (whatsmeow).

Причина: `GET /api/{session}/groups` у GOWS повертає ключі в Go-стилі з великої літери — `JID`, `Name`, `OwnerJID` — тоді як NOWEB давав `id`, `subject`/`name`. Парсер у `getChatsSafe()` читав лише NOWEB-ключі → кожна група зводилась до порожнього `id` і відфільтровувалась, список виходив пустий.

Фікс (`index.cjs`, waha-гілка `getChatsSafe()`): додано фолбеки на GOWS-ключі — `id._serialized || id || JID || jid` для ідентифікатора та `subject || name || Name || groupMetadata.subject` для назви. Панель тягне чати через `/api/messenger-chats`, чия WA-гілка вже WAHA-свідома (`!WA_SEND_VIA_WAHA && …`), тож після виправлення парсингу обидва шляхи (початкове відкриття й «Оновити») повертають усі групи. Перевірено на проді: 28 груп із коректними назвами, і без `refresh`, і з `refresh=1`.

---

## 2026-11-13 — Watchdog: детекція застряглого STARTING у session-status тригері

Інцидент: GOWS-сесія **зависла в STARTING** на кілька хвилин — кожна відправка падала, доставка стала, але сесія ніколи не стала ні FAILED, ні WORKING. Session-status тригер ловив лише `FAILED`/`SCAN_QR` → застрягла STARTING **прослизала** (drought теж не встиг — 4-хв поріг). Відновлено ручним `docker restart swbot-waha-gows`.

Фікс (`index.cjs`, 60-с чекер): у session-status перевірку додано гілку `STARTING`. Короткий STARTING нормальний (рестарт ~8с), але якщо сесія в STARTING **довше** за `WA_STARTING_STUCK_SEC` (нова env, деф. **180с**) → ERROR-лог + `wahaRecoverSession('session-starting-stuck')` (у межах cooldown). Відстежуємо `sessionStartingSince`; WORKING/будь-який не-STARTING скидає годинник; grace-reset після рестарту теж скидає. Тепер session-status покриває всі «зависання»: FAILED→рестарт, SCAN_QR→алерт на QR, STARTING-stuck→рестарт.

---

## 2026-11-11 — Watchdog: тригер «посуха успішних відправок» (send-drought)

Привід: GOWS-«slow-burn» сплеск (~6 реальних провалів/10хв, 0 успішних відправок ~4хв, останній форвард 4.4хв тому) — але це трохи **нижче** порога sustained (10/15хв), тож watchdog мовчав, а вихід деградував. Лічильникові пороги (burst/sustained) принципово пропускають крайові випадки.

Фікс (`index.cjs`, `recordSendFailure`): додано 3-й тригер — **send-drought**. Відстежуємо `lastWaSendOkAt` (час останньої **успішної** WA-відправки; ставиться у 3 точках успіху). Рестарт, коли `failsWithin(WA_WATCHDOG_DROUGHT_SEC) ≥ WA_WATCHDOG_DROUGHT_MIN_FAILS` **І** жодної успішної відправки понад `WA_WATCHDOG_DROUGHT_SEC` (нові env, деф. **3 провали + 240с**). Reason = `send-drought`. Це сигнал «вихід реально не працює», адаптивний до трафіку: успіх скидає `lastWaSendOkAt`, тож фоновий шум (поодинокий провал між успіхами) не озброює тригер. `lastWaSendOkAt` скидається й у grace-reset після рестарту (щоб не фаєрити під час warmup). Burst/sustained без змін. Тепер усі 3 send-тригери: щільна пачка (burst), повільне накопичення (sustained), деградація виходу незалежно від кількості (drought).

---

## 2026-11-08 — Watchdog: прямий тригер за СТАТУСОМ сесії (FAILED/SCAN_QR)

Інцидент: GOWS-сесія вночі впала в **FAILED** (розлінкувало, як NOWEB 03.11) ~06:44 UTC — кожна відправка 422, WA-вихід стояв ~7 хв. Watchdog **мовчав**: усі його тригери **лічать кількість** провалів (burst 5/60с, sustained 10/15хв), а при низькому нічному трафіку мертва сесія дає лише ~1 провал/1-2хв — порогів не дотягує. Тобто **повністю мертва сесія з рідкими відправками прослизала повз watchdog**. Відновлено вручну: session-restart (перевів у SCAN_QR) + новий QR-перелінк.

Фікс (`index.cjs`, 60-с чекер): додано **пряме опитування статусу сесії** (`GET /api/sessions/{session}`) незалежно від лічильників провалів. `FAILED` → лог ERROR + авто-`wahaRecoverSession('session-failed')` (у межах cooldown). `SCAN_QR_CODE` → гучний ERROR `WA SESSION NEEDS RE-LINK (QR)` (рестарт не поможе — потрібен скан людиною). Обидва throttled 2 хв. Тепер мертва/розлінкована сесія виявляється за ≤60с і або самолікується, або голосно сигналить про потребу QR — без «тихого висіння». Перевірено: при WORKING перевірка мовчить (0 хибних алертів).

---

## 2026-11-07 — Watchdog: другий тригер — стійкий send-failure rate (slow-burn)

Привід: на GOWS трапився «шорсткий» період — ~1 `WAHA send failed`/хв ~30 хв, але **жодної пачки 5/60с**, тож burst-тригер не спрацював; частина форвардів губилась, поки вручну не зробили `docker restart swbot-waha-gows` (освіжило сокет, rate впав ~4×).

Фікс (`index.cjs`, `recordSendFailure`): додано **SUSTAINED-тригер** поряд із BURST. Відновлення сесії тепер і коли `failsWithin(WA_WATCHDOG_FAIL_SUSTAINED_WINDOW_MS)` ≥ `WA_WATCHDOG_FAIL_SUSTAINED` (нові env, деф. **10 за 15 хв**) — ловить повільне накопичення провалів, що не дає пачки. Reason у логу = `send-failure-sustained`. Пороги відділяють фон (~1-2/15хв) від інциденту (~15/15хв). Cooldown 15 хв спільний; `sendFailTimes` ретеншн розширено до max(5хв, STALL_SEC, SUSTAINED_WINDOW). Burst-тригер і ack-гейт без змін. Нагадування: watchdog робить **session**-restart (`/api/sessions/default/restart`) — якщо для GOWS send-patch його виявиться замало, ескалювати до container-restart.

---

## 2026-11-04 — Міграція WhatsApp-рушія NOWEB → GOWS (whatsmeow); прод на GOWS

Причина: NOWEB/Baileys-сокет хронічно нестабільний — застої доставки кожні ~16 хв, FAILED-сесія 03.11 (ручний QR-перелінк), витік памʼяті ~500 MB/год (до 10 GB за 20 год, на межі OOM). GOWS — Go-рушій WAHA на базі whatsmeow, «майбутня заміна NOWEB», доступний на Core.

Перехід shadow→promote (один QR):
- **Shadow-валідація:** 2-й контейнер `swbot-waha-gows` (:3016, `WHATSAPP_DEFAULT_ENGINE=GOWS`), залінкований як 2-й пристрій того ж номера, вебхук на капче-листенер. Зловлено реальні `message.any`/`message.ack`/медіа.
- **Паритет = DROP-IN, правок коду НЕ треба.** Наш `wahaExtractMessage`/`rawWaId`/`wahaDownloadMedia` відпрацювали всі GOWS-payload'и без змін (0 провалів): id-формат той самий (`true_…@g.us_3EB0…_…@lid`), топ-поля `from/fromMe/body/hasMedia/timestamp/ack/ackName/participant` ідентичні, медіа `media.url`→pathname працює.
- **Promotion (без нового QR):** вебхук GOWS-сесії → реальний ендпоінт бота + токен; `.env` `WAHA_API_URL=:3006→:3016`, `WAHA_API_KEY→gowsshadow`; NOWEB-сесію на :3006 **зупинено** (проти подвійного прийому); рестарт бота.
- Перевірено наживо на GOWS: вхідні групи, текст, **медіа**, WA→Signal, FastAPI — усе йде.

Відкат (миттєвий, без QR): NOWEB-контейнер `swbot-waha`:3006 лишається (сесія STOPPED, creds на диску) — старт сесії + `.env` назад на :3006/старий ключ + рестарт. Бекап `.env.bak_gows_cutover_*`.

Follow-ups: `waha_mem_guard.sh` перенацілено на `swbot-waha-gows`; НЕ видаляти GOWS-контейнер (без volume → втрата сесії); OPERATIONS.md runbook посилається на `swbot-waha` — оновити імʼя контейнера для GOWS. Код/роутинг не змінювались — лише інфраструктура й `.env`.

---

## 2026-11-02 — Watchdog: поріг застою доставки скорочено 30хв→15хв (env-тюнінг)

Hard-застій уперше спрацював у проді (15:29 UTC, `reason:ack-flow-stall-hard`, sendsSinceAck:31, 0 провалів відправки) — підтвердив заплатку 29.10 наживо: авто-рестарт сесії за ~1.2с, форварди відновились ~за 50с. Але до спрацювання був ~30-хв проміжок застою вихідної доставки. За запитом користувача вікно скорочено вдвічі.

Прод `.env` (код не чіпано): `WA_DELIVERY_STALL_SEC` 1800→**900** (тривога/рестарт за 15 хв без server-ack), `WA_DELIVERY_STALL_HARD_SENDS` дефолт 30→**15** у .env (щоб hard-застій лишався досяжним у вдвічі коротшому вікні: ~1 відправка/хв ⇒ ~15 за 15 хв). `WA_DELIVERY_STALL_MIN_SENDS=15` без змін → MIN=HARD=15, сіра зона 15–30 згортається: 15 неотриманих відправок + 15 хв без ack = однозначний рестарт. Безпечно (0 ack на 15 відправок — застій, не розрідженість). Cooldown 15 хв. .env збекаплено. Рестарт 15:42 UTC.

---

## 2026-11-02 — /api/push/send: виключено з контент-дедупу + реальний статус у відповіді

Баг на стику ГОІ↔SWBot (повідомив агент radio_63ombr): ГОІ шле у WhatsApp-чат втрати двома повідомленнями — унікальне перехоплення + короткий коментар виду `N - 200 - причина: невідомо`. Коментар для різних втрат **байт-у-байт однаковий**, тож у проді (`WA_DEDUP_MODE=active`, вікно 20 хв) другий і наступні ідентичні коментарі **тихо пропускалися** контент-дедупом на виході. Гірше — `/api/push/send` повертав `{ok:true}` навіть при пропуску, тож ГОІ показував «Надіслано». Відтворено в живому логу (08:08:45 UTC: `Forward skipped: duplicate content` одразу перед `Direct push sent`). Дедуп задуманий проти fan-in дублів форварду, а не навмисних прямих API-пушів.

Фікс (`index.cjs`):
1. `sendWithRateLimit`/`sendMediaWithRateLimit` отримали опційний `opts={skipDedup}`; гард `guardForwardDuplicate` тепер `!opts.skipDedup && …`. Функції повертають **boolean** (`true`=віддано, `false`=пропущено дедупом). Рейт-ліміт `SEND_DELAY_MS` збережено.
2. Лише обробник `/api/push/send` кличе з `{ skipDedup: true }`. **Усі 9 форвард-викликів flows не чіпано** — там дедуп лишається.
3. `/api/push/send` тепер повертає **реальний статус** `{ ok:true, sent:<bool> }` (було завжди `{ok:true}`), і логує `sent` у `Direct push sent`.

Перевірка: 2× ідентичний текст у self-chat через push <20 хв → обидва `{"ok":true,"sent":true}`, 0 `duplicate content` на push-шляху; форвард-дедуп структурно недоторканий. Зворотно-сумісно (`opts` опційний). Зміни лише у push-шляху (моя зона); роутинг-матчинг не чіпано.

---

## 2026-10-30 — Фільтр частот: числове порівняння з допуском (замість підрядкового)

Було: фільтр частот у flows звіряв **підрядком** (`hay.includes(token)`) — спільно з keywords. Наслідки: `153.215` і `153.2150` НЕ еквівалентні (однобічне входження: коротший ловив довший, не навпаки), а короткий токен ловив зайве (`145.8` збігався з `145.825`, `145.8125`, `1145.8…`).

Стало (`index.cjs`, тільки частотний шлях; keywords лишились підрядком): нові `freqFilterMatches()` + `extractFreqNumbers()`. Токени з десятковою крапкою (`153.215`) парсяться в число і звіряються **числово з допуском** проти всіх частотоподібних чисел тексту (регекс `\d{2,3}\.\d{1,4}`, діапазон 30–1000 МГц відсікає дати/час). Тепер `153.215` = `153.2150` в обидва боки; `145.8` ловить лише `145.800`, не сусідні канали. Токен **без** крапки (`153`) або нечисловий → фолбек на підрядок (стара поведінка «діапазон/текст» збережена, напр. `153` = уся 153.x). Допуск: env **`FREQ_FILTER_TOL_KHZ`** (деф. **0** = точна рівність).

Застереження щодо допуску: у даних є мережі, розрізнені **4-м знаком** (напр. `164.1000` vs `164.1001` = 0.1 кГц). Тому дефолт 0; будь-який допуск ≥0.1 кГц їх **злив би**. Піднімати `FREQ_FILTER_TOL_KHZ` лише свідомо. Перевірено автономним тестом (15/15 кейсів на tol=0). `*` і порожні поля — без змін. Роутинг-матчинг (chatKey/alias) не чіпано — лише контент-фільтр за явним дозволом користувача.

---

## 2026-10-29 — Watchdog: виправлено гейт застою, що придушував РЕАЛЬНІ застої доставки

Симптом (видно у групі «Перехоплення 63»): перехоплення, створені вночі ~04:57–05:00 Київ, доставились у WhatsApp усім батчем лише о ~09:36 — затримка ~4.5 год, попри працюючий watchdog.

Причина (підтверджено логами): вночі 00:42–01:12 UTC server-ack від WhatsApp **повністю замерзли** (`totalServerAcks` стояв ~годину, `sendsSinceAck` ріс 19→74). Детектор підняв `WA OUTBOUND DELIVERY STALLED` 8 разів, але **рестартів 0, 6 придушено**. Гейт, доданий 2026-10-27 («загартування тригера»), вимагав **корелюючого провалу відправки** (`retries exhausted`) — а це **інший клас** поломки. Мовчазний застій («18-год затримка») = `sendText` **успішний** (PENDING), провалів 0 → гейт блокував саме той режим, заради якого існує монітор. Сокет ожив сам о ~07:xx UTC і вивалив чергу батчем.

Фікс (`index.cjs`, 60-с чекер): дискримінація «розрідженість NOWEB vs реальний застій» **за глибиною**, а не за наявністю провалу. HARD-застій = багато неотриманих відправок при НУЛЬОВОМУ прирості ack за все вікно (розрідженість дала б хоч один ack). Рестарт тепер спрацьовує на: `failsInWindow ≥ 1` **АБО** `sendsSinceAck ≥ WA_DELIVERY_STALL_HARD_SENDS` (нова env, деф. **30**). Гейт із провалом лишається для сірої зони 15–30; burst-тригер не змінено. Reason у логу відновлення для цього шляху = `ack-flow-stall-hard`.

Нова env: `WA_DELIVERY_STALL_HARD_SENDS` (деф. 30). Стопгап до міграції на whatsmeow (корінь — нестабільний сокет Baileys).

---

## 2026-10-27 — Фікс +1 год на панелі: час у «Журналі активності» тепер DST-коректний

Симптом: час у журналі активності показувався **на +1 год завищено** після переходу на зимовий час (панель «21:01» = реальні 20:01 Київ). Причина: `appendLog()` у `public/index.html` (рядок ~1371) додавав до UTC **захардкоджені +3 год** (`d.getTime() + 3*60*60*1000`) — літній зсув. Той самий клас бага, що й DST-фікс delayMeter (2026-10-25), але на боці **відображення**.

Фікс: замінено на DST-коректне `d.toLocaleTimeString('uk-UA', { timeZone: 'Europe/Kyiv', hour12: false })` (+2 зима / +3 літо автоматично). Перевірено: 06:42 UTC → 08:42 (зима), 09:42 (літо). Панель віддається статикою — досить перезавантажити сторінку. `lastSeenAt` (рядок ~2886) вже коректний (браузерний локальний час).

---

## 2026-10-26 — Watchdog авто-відновлення сесії WAHA (самолікування застоїв/таймаутів доставки)

Доповнення до монітора доставки (нижче): монітор лише **виявляв** проблему — тепер додано **авто-відновлення**. Приводом став живий епізод: ~30 хв після авто-рестарту бота+WAHA (17:29 UTC) пішла пачка `WAHA send failed (retries exhausted)` — `timeout of 30000ms exceeded` на `sendText` → провал пересилання WA→WA і Signal→WA (сокет Baileys ще доустановлювався). Самовідновилось, але без втручання могло б і залипнути.

Watchdog (`index.cjs`) має **два тригери** — обидва симптоми тієї самої нестабільності сокета:
1. **Пачка провалів** `sendText` (таймаути/вичерпані ретраї) — `recordSendFailure()` рахує провали; ≥`WA_WATCHDOG_FAIL_BURST` (5) за 60с → миттєве відновлення (inline, fire-and-forget).
2. **Застій ack-потоку** (немає серверного ack >30 хв при активних надсиланнях) — з 60с-чекера.

Дія: `wahaRecoverSession()` робить `POST /api/sessions/{session}/restart` (перевірено — повертає **201**), з фолбеком на `/stop`+`/start`. Cooldown `WA_WATCHDOG_COOLDOWN_MS` (15 хв) → максимум ~4 відновлення/год, щоб невиправний стан (напр. бан акаунта) не став штормом рестартів. Після відновлення скидає лічильники + дає сокету grace.

Ручний тригер: `POST /api/admin/waha-recover` (bypass cooldown) — для валідації/форсованого відновлення.

**Загартування тригера застою (2026-10-27):** за першу ніч watchdog спрацював 6× (4 з них — «застій ack»). Частина «застоїв» могла бути **хибною** (на NOWEB ack спорадичний → у тихі години 30 хв без ack ≠ реальний застій), а зайвий рестарт при активних flows ризикує **stale-replay** у бойові групи. Тому рестарт по «застою ack» тепер вимагає **підтвердження ≥1 реальним провалом `sendText`** у тому ж вікні (`failsWithin(WA_DELIVERY_STALL_SEC)`; ретенція провалів піднята з 5 хв до вікна застою). Непідтверджений застій → лише `WARN 'WA ack-stall NOT restarted…'`, без рестарту. Тригер по **пачці провалів** лишився незалежним (провали = завжди реальна проблема). Спостереження: сокет WAHA/Baileys **хронічно нестабільний** (деградує ~щогодини, мем 450MB→1GB/11год) — плановано перехід на whatsmeow (вечір 2026-10-27).

**Перевірено наживо:** ручний тригер → `{ok:true, method:"restart", status:201}`; сесія WORKING→STARTING(t+2с)→**WORKING(t+5с)**; вхідні вебхуки відновились за ~24с; помилок каскаду немає. Повне відновлення сокета — **~5 секунд** (замість годин ручного очікування).

ENV: `WA_WATCHDOG=on`, `WA_WATCHDOG_FAIL_BURST=5`, `WA_WATCHDOG_COOLDOWN_MS=900000`.

---

## 2026-10-26 — Моніторинг доставки WA: детектор застою ack-потоку (ловить «18-годинну» затримку доставки)

Проблема: перехоплення іноді публікувались у WhatsApp-групи із затримкою до **18 годин** (SWBot пересилав вчасно — ~2 хв — але WhatsApp фактично доставляв набагато пізніше). Існуючий `delayMeter` цього **не бачить**: він міряє `forward_time − content_time` (власний час пересилання SWBot), а не фактичну доставку WhatsApp. Затримка — у шарі WAHA/Baileys **після** того, як SWBot віддав повідомлення.

Що з'ясовано емпірично (WAHA NOWEB CORE, verified 2026-10-26):
- Реальний сигнал доставки — подія `message.ack` (`ack>=2` = дійшло до серверів WhatsApp). Додано `message.ack` до вебхук-подій сесії.
- **ack сесію матчиться коректно**: payload.id `true_<participant@lid>_<3EB0…>` → той самий `3EB0…`, що у відповіді `sendText` (`rawWaId()`); `matched:true`, `ack:2`.
- **АЛЕ** на NOWEB CORE `ack>=2` приходить лише **спорадично**: багато групових надсилань (і навіть self-chat) **не отримують серверного ack взагалі** (контрольний тест: 0/3 за 3 хв; self-chat лише `ack:1`). Тож по-повідомленнєвий трекінг «застряглих» давав би хибні тривоги на нормальному трафіку.
- Проте **в сукупності** ack-потік не пересихає: ~8 серверних ack на 44 надсилання за ~5 хв (≈1–2/хв по всьому потоку).

Рішення — детектор **застою ack-потоку** (не по-повідомленнєвий):
- Відстежуємо `lastServerAckAt` + `sendsSinceServerAck`. Будь-який `ack>=2` (для будь-якого повідомлення) доводить, що вихідний сокет живий → скидає лічильник.
- Тривога `ERROR 'WA OUTBOUND DELIVERY STALLED…'` (throttle 5 хв), якщо `sendsSinceServerAck >= WA_DELIVERY_STALL_MIN_SENDS` (15) **і** жодного серверного ack понад `WA_DELIVERY_STALL_SEC` (1800с=30хв).
- `pendingDeliveries` збережено лише для вимірювання **латентності**: коли застій «проллється», `WARN 'WA delivery was slow (finally acked)'` надрукує справжню латентність (напр. `latencySec: 64800`). Прюн записів >24 год.
- Debug-логи під прапором `WA_DELIVERY_DEBUG=1` (за замовч. 0).

ENV: `WA_DELIVERY_MONITOR=on`, `WA_DELIVERY_STALL_SEC=1800`, `WA_DELIVERY_STALL_MIN_SENDS=15`, `WA_DELIVERY_STUCK_SEC=120` (поріг лог-латентності), `WA_DELIVERY_DEBUG=0`.
Перевірено: холодний старт без хибних тривог (0 за два цикли по 60с), ack-потік живий, вихідні push-надсилання тривають. Файли: `index.cjs` (`recordPendingDelivery`/`handleDeliveryAck`/60с-чекер/вебхук `message.ack`).

---

## 2026-10-25 — Waha-режим: лістинг WA-чатів для панелі (нові групи зʼявляються)

Симптом: нова WhatsApp-група не зʼявлялась у пікері «КУДИ НАДСИЛАТИ» при створенні автоматизації, хоча WAHA її бачить. Причина: `getChatsSafe()` ходив лише через webjs (`client.pupPage.evaluate`), а в waha-режимі `client=null` → лістинг падав → `/api/messenger-chats` віддавав старий кеш (з часів до cutover).

Фікс:
- `getChatsSafe()` зроблено engine-aware: у waha-режимі бере **групи з WAHA** `GET /api/{session}/groups`. WAHA повертає **словник** `{ "<id>@g.us": {id, subject, …} }` — обробляється через `Object.values` (також масив / `{groups:[]}`).
- Знято webjs-guard `if (!client …)` у гілці WhatsApp-refresh `/api/messenger-chats` для waha (`!WA_SEND_VIA_WAHA && (!client || !state.ready)`).
- Перевірено: `messenger-chats?platform=whatsapp&refresh=1` → 27 груп, нова «Пеленги ОБТВР» присутня.
- *(Примітка: той самий webjs-guard лишився в `/api/chats?live=1` та `/api/push/chats` — за потреби зняти аналогічно.)*

---

## 2026-10-25 — Фікс DST: час-у-тексті тепер DST-коректний (Europe/Kyiv)

Симптом: після переходу на зимовий час (ніч 25.10, Київ UTC+3→UTC+2) delayMeter показував затримки **+60 хв** (реальні ~3–5 хв → «64 хв»). Причина: парсинг часу жорстко віднімав 3 год (`hh - 3`, літній зсув).

Фікс: додано `kyivOffsetMs()` + `kyivWallToUtcMs()` (DST-коректна конвертація через `Europe/Kyiv`, +3 літо / +2 зима). Застосовано в: `parseMessageTimestamp` (delayMeter), `interceptContentTs` (freq+time дедуп), `getMaxIdleMinutes` (idle-алерти «немає повідомлень»). Перевірено: зима 04:06 Київ→02:06 UTC (затримка 3 хв, не 63), літо коректно +3; фантомні алерти зникли.

---

## 2026-10-17 — Stale-replay guard (WAHA реплеїть старі повідомлення) + фікс ретенції логу

Симптом: у бойові групи періодично (щодня) летять **вчорашні** перехоплення. Причина: WAHA NOWEB (Baileys) при reconnect/ресинку **повторно віддає старі повідомлення** у вебхук `message.any`; єдиний захист — дедуп за message-id (`waSeenMessageIds`, cap 8000, витісняє старі), тож коли id вчорашніх вже витіснені — реплей проходить як нове. **Фільтра за віком не було.**

- **Stale-guard у вебхуку** (`isStaleWaMessage`): відкидає повідомлення, чий **WA send-timestamp** старший за `WA_STALE_MAX_SEC` (900с). Реальний затриманий форвард має свіжий час відправки; лише реплей історії — старий. Логує і `waAgeSec`, і `contentAgeSec` → розрізняє реплей WAHA (старий wa_age) vs перепост джерелом (свіжий wa_age). Режими `WA_STALE_MODE=off|shadow|active`. **Старт у shadow** (лог, не ріже) — для калібрування на наступному флуді.
- **Фікс ретенції `bot.log`:** `truncateFileIfTooLarge` раніше **повністю стирала** файл при ліміті (втрата форензики кожні ~год). Тепер тримає **останню половину**; кеп 20→**50 MB**.

---

## 2026-10-16 — Контент-дедуп пересилань (захист хаба від fan-in дублів)

Проблема: один і той самий перехоплення часто викладають у кількох джерелах (ОЧЕРЕТ/WA + Лісництво/Каменярі/Signal + Пеленги/ВУХО/WA), і 3–5 різних флоу зливаються в один хаб «Перехоплення 63». Кожне джерело проходить свій фільтр (157.7250 є у списках частот Лісництва й Каменярі; «37 мсп» — у keywords ВУХО; Пеленги = `*`), тож хаб отримує той самий текст кілька разів. Це НЕ баг WAHA (друга копія приходила й через Signal) — це топологія fan-in. Джерело-стороною копії не розрізнити.

Рішення: дедуп на **виході**, у єдиному чокпойнті `sendWithRateLimit`/`sendMediaWithRateLimit` (його проходять і WA→WA, і Signal→WA). Перед відправкою в ціль пропускаємо, якщо **ідентичний нормалізований текст уже слався в ту саму ціль** за вікно. Не торкається матчінгу/роутингу (freeze) і не зачіпає Перехоплення→ГОІ/Signal relay (той не йде через цей чокпойнт; у ГОІ власний дедуп).

- Нормалізація (`dedupKeyText`): прибирає рядки-роздільники/підписи (`-{3,}`, напр. `----- 120 ОБр ТрО -----`), згортає пробіли, lower-case. Рядок-час перехоплення ЛИШАЄТЬСЯ в хеші → різні перехоплення ніколи не колізують (0 хибнопозитивних), тож вікно можна робити великим безпечно.
- `isDuplicateForward`/`guardForwardDuplicate`: Map `${target}\n${hash}`→ts, прюнінг >5000.
- Режими через `.env` `WA_DEDUP_MODE` = `off|shadow|active`; вікно `WA_DEDUP_WINDOW_MS`.
- Калібрування: детермінований тест (копії з різними підписами → однаковий хеш; різні перехоплення → різний) + shadow на живому трафіку (ловив реальні дублі в Перехоплення та `…027@lid`, 0 хибних).
- **Прод 2026-10-16: `active`, вікно `1200000` (20 хв)** — покриває й віддалені кросджерельні копії (спостережено дубль через ~16 хв).
- Відкинутий дубль логується `Forward skipped: duplicate content` + лічильник `wa_dup_content` (у shadow — `Forward DUP (shadow, would skip)`).

---

## 2026-10-15 — Прибрано лог-шум від транзієнтних WAHA-ретраїв

`wahaApiSend()` зрідка ловить транзієнтний HTTP 500 від WAHA (NOWEB/Baileys на мить зайнятий) і добиває ретраєм — повідомлення не губляться. Проміжні спроби раніше логувались як `WARN "WAHA send failed, retrying"` (+ `INFO "WAHA send succeeded on retry"`), що засмічувало лог.

Зміна в `index.cjs` (`wahaApiSend`): ретраї тепер **тихі**; логується лише **остаточна невдача** після вичерпання спроб — один запис `ERROR "WAHA send failed (retries exhausted)" {endpoint, attempts, status, error}`. Це також коректно для вартового: справжня фінальна невдача тепер потрапляє в `ERROR`-фільтр, а транзієнтний шум — ні.

---

## 2026-10-13 — WAHA (NOWEB) міграція WhatsApp-транспорту: shadow + send-адаптер + hybrid

Мета: прибрати WA-Chromium (webjs тримає ~1 ядро 24/7 і зависає на медіа-надсиланні на 60с, часто дропаючи картинки). Переходимо на **WAHA NOWEB** (Baileys, без браузера) — як у SWApp. Контейнер `swbot-waha` (devlikeapro/waha, NOWEB) на порту 3006, залінкований до `+380500641672`.

Прапор `WA_ENGINE` (у `.env`), 3 режими:
- `webjs` (дефолт) — усе через whatsapp-web.js, без змін;
- `hybrid` — webjs **приймає**, усі WA-надсилання через WAHA (лікує дроп медіа; Chromium ще крутиться);
- `waha` — повне перемикання (WAHA приймає+надсилає, webjs не стартує → ядро вільне). *(cutover ще не зроблено.)*

Зміни в `index.cjs`:
- Shadow-вебхук `POST /api/waha/webhook` (виняток в `panelAuthMiddleware`, захист `X-Webhook-Token`=`WAHA_WEBHOOK_SECRET`) — ганяє ті самі `flowMatchesMessage`+фільтри, що webjs, і логує `WAHA shadow {wouldForward, note:"SHADOW — not sending"}`; `GET /api/waha/shadow-stats`. Паритет прийому/матчінгу з webjs — **7/7** у паралельному вікні.
- `wahaApiSend()` + `sendWithRateLimit`/`sendMediaWithRateLimit` зроблено engine-aware: у `hybrid`/`waha` надсилання йде через WAHA (`sendText`/`sendImage`/`sendFile`). Прямий тест: текст 0.8с, картинка **1.3с** (проти webjs 60с зависання).
- WAHA-send валідовано у hybrid наживо (forward'и `engine:"waha"`, 0 зависань медіа).
- Нові env: `WA_ENGINE`, `WAHA_API_URL`, `WAHA_API_KEY`, `WAHA_SESSION`, `WAHA_WEBHOOK_SECRET`.

**Ретрай WAHA-send (2026-10-14):** `wahaApiSend` з ретраєм (`WAHA_SEND_RETRIES`=2, `WAHA_SEND_RETRY_DELAY_MS`=1500) на 5xx/429/timeout/ECONN* — Baileys `not-acceptable` (HTTP 500) транзієнтний, ретрай рятує. Стосується WA→WA, Signal→WA, push. Лог `WAHA send failed, retrying`/`WAHA send succeeded on retry`. (Нічна обкатка hybrid: 1052 forward'ів через WAHA, 36 картинок, 0 webjs-зависань; втрати — 3 WAHA-send без ретраю (цей фікс) + 4 webjs media-download (лікує cutover).)

**TODO для `waha`-cutover:** engine-aware guard'и готовності (`index.cjs:3272/3360/4617` зараз чекають webjs); вебхук має **пересилати** (не лише shadow) + завантаження медіа з WAHA; не стартувати webjs. План — `docs/WAHA_MIGRATION.md`.

## 2026-10-15 (пізніше) — ✅ ПОВНИЙ CUTOVER на WAHA-only (`WA_ENGINE=waha`, webjs OFF)

Мета досягнута: прибрано дводевайсність (застарілі повідомлення), збережено фікс медіа, **звільнено ядро CPU**.

Код (`index.cjs`, усе за прапором `WA_ENGINE==='waha'`):
- `handleWaFlow(flow,msg,chatId,rawText)` — пер-flow диспетч `message_create` **винесено** у спільну модульну функцію (node-рефактор, бо файл CRLF); і webjs, і WAHA-вебхук кличуть її → одна логіка.
- Вебхук `/api/waha/webhook` у `waha` реально **пересилає** (не shadow): будує нормалізований `msg` (медіа через `_waha`), дедуп за `messageId`, кличе `handleWaFlow`.
- `wahaDownloadMedia()` + `downloadMediaSafe`/`forwardFlowMediaToTarget` engine-aware (медіа тягнеться з WAHA files API).
- Send-guard'и engine-aware (`!WA_SEND_VIA_WAHA && (!client||!state.ready)`): Signal→WA, FastAPI-actions, `/api/push/send`.
- `startBot()` у `waha` **не стартує webjs/puppeteer** (ядро вільне), позначає `state.ready`, `clientInfo.platform='waha'`.

Деплой/валідація: спершу сплячим (`WA_ENGINE=webjs`) — підтверджено, що webjs не зламався (усі напрямки через `handleWaFlow`, 0 помилок); потім flip у тихе вікно (старт WAHA-сесії + `WA_ENGINE=waha` + рестарт).

Результат (заміряно): **0 Chromium-процесів**, load avg **1.9→0.30**, node 3.5%, swbot-waha ~7%. Усі напрямки (WA→WA `engine:waha`, WA→Signal, WA→ГОІ) працюють, 0 помилок, один пристрій.

Відомі обмеження у waha: `/api/push/chats` (лістинг для UI-пікера) → 503 (нема webjs getChats); `state.ready` статичний. Відкат: `WA_ENGINE=webjs` + стоп WAHA-сесії + рестарт.

## 2026-10-15 — ВІДКАТ на чистий webjs (hybrid дводевайсність → застарілі повідомлення в бойову групу)

- **Проблема:** у hybrid два лінковані пристрої на одному номері (webjs+WAHA). WAHA-сесія нестабільна (переконекти) → **відкладені/застряглі надсилання**: бот пересилає перехоплення вчасно, а WAHA доставляє той SEND годинами пізніше (повідомлення, переслане 11:03, зʼявилось у «Перехоплення 63» о 14:30 як fromMe без нового джерела). Операційно небезпечно — застаріле бойове перехоплення в живій групі. Дедуп не рятує (це не прийом-дублі: `wa_dup_resync`=0, а відкладені SEND).
- **Доказ дводевайсності:** SWApp WAHA (один пристрій, без webjs) робить 288 переконектів/12год і працює 5+ тижнів без проблем → часті переконекти = норма Baileys; біда саме в комбо webjs+WAHA.
- **Відкат (Варіант 1):** `WA_ENGINE=webjs` + зупинено WAHA-сесію (`/api/sessions/default/stop`, лінк збережено) + рестарт. Перевірено: `Forward sent engine:"webjs"`, 0 engine:waha, 0 помилок. Повертаються webjs-зависання медіа (~0.4%) — прийнятний компроміс.
- **Призначення лишається WAHA-only (повний cutover, webjs OFF)** — прибирає дводевайсність, зберігає фікс медіа, звільняє ядро. Писати ретельно (план у `docs/WAHA_MIGRATION.md`), потім перемкнути.

## 2026-10-14 — WA-дедуп за messageId (захист від webjs-ресинку) + WAHA-send ретрай

- **Інцидент:** webjs (WhatsApp Web) пересинхронізувався і повторно віддав ~5-год бэклог старих повідомлень із WA-джерел (ВУХО/Очерет) → бот re-переслав дублі застарілих перехоплень у бойову «Перехоплення 63». Тригер — переконект WAHA-сесії (дводевайсність hybrid: webjs+WAHA на одному номері струснули спільний multi-device стан). Бэклог злився сам, але клас інциденту треба було закрити.
- **Фікс:** WA-дедуп за `msg.id._serialized` у `message_create` (дзеркало Signal `signalSeenMessageIds`): `waSeenMessageIds` (Set, кеп 8000) + **персист** `data/wa-seen-ids.json` (`loadWaSeenIds`/`saveWaSeenIds`, throttle 5с) — тож і рестарт не флудить. Повтор → `noteIgnored('wa_dup_resync')`, без пересилання. Пре-сід 1687 id з логу перед деплоєм, щоб рестарт не ресинкнув у порожній дедуп.
- **WAHA-send ретрай** (раніше того дня): `wahaApiSend` з ретраєм на 5xx/429/timeout. NB: 422 (під час переконекту WAHA-сесії) наразі НЕ ретраїться — кандидат на розширення (транзієнт).

## 2026-10-13 — FastAPI (GOI ingest): ретрай на транзієнтні збої

- Симптом: при короткому зависанні ГОІ (один uvicorn-воркер блокується сплеском → клієнт відпадає, на боці ГОІ `ClientDisconnect` на `app/routers/ingest.py:35`) ingest-POST падав `timeout 30с`/5xx **без ретраю** → перехоплення губилися (інцидент 2026-10-11: ~34 втрачених за ~48с вікно блокування воркера).
- `postToFastAPI` тепер з ретраєм: до 3 спроб (`FASTAPI_RETRIES`=2, пауза `FASTAPI_RETRY_DELAY_MS`=2000мс) на таймаут/обрив (`ECONNABORTED`/`ECONNRESET`/`ECONNREFUSED`/`socket hang up`)/5xx/429. 4xx (битий payload) — fail-fast без ретраю. Логи `FastAPI POST failed, retrying` / `FastAPI POST succeeded on retry`. Стосується обох напрямків (Signal→ГОІ і WA→ГОІ — обидва через `postToFastAPI`).
- Це пом'якшення на боці бота; корінь (синхронний блокуючий `process_whatsapp_payload` в async-ендпоінті + один воркер) усуває агент ГОІ (threadpool/черга). Backup серверного файлу: `index.cjs.bak_*`.

## 2026-09-30 — WA→Signal: ретрай на транзієнтні 400/timeout + видиме тіло помилки

- Симптом: на бусій групі-агрегаторі «Перехоплення 63 (W->S)» під сплеском ~6.5% відправок WA→Signal падали (`400` або `timeout 30с`) — signal-cli не встигав. Ціль/бридж валідні (прямий тест `{"ok":true}`), тобто транзієнт під навантаженням.
- `sendSignalMessage` тепер з ретраєм: до 3 спроб (`SIGNAL_SEND_RETRIES`=2, пауза `SIGNAL_SEND_RETRY_DELAY_MS`=1500мс) на статуси 400/429/5xx і timeout. Лог `Signal send failed, retrying` / `Signal send succeeded on retry`.
- `signalApiRequest` тепер кладе `body` (відповідь бриджу/signal-cli) у `signalContext`, а лог `WA→Signal відправка провалена` показує `status` + `body` — щоб бачити точну причину 400 (раніше було лише «status code 400»).

## 2026-09-20 — Форк Eonus21: полагоджено список чатів і завантаження медіа (модулі переїхали)

- Після переходу на форк Eonus21 два наші обходи перестали працювати, бо форк/WA Web 2.3000.x тримають внутрішні об'єкти не в `window.Store`, а в іменованих модулях:
  - `getChatsSafe()` читав `window.Store.Chat.getModelsArray()` (порожній) → **0 груп** → `/api/push/chats` порожній → ГОІ не бачив актуальних груп (пушив у застарілий chat_id). Виправлено: `window.require('WAWebCollections').Chat.getModelsArray()`, fallback на `Store.Chat`.
  - `downloadMediaSafe()` викликав `window.Store.DownloadManager.downloadAndMaybeDecrypt` (undefined, 16 помилок) → медіа з WA (WA→Signal, WA→WA) не завантажувалось. Виправлено: `window.require('WAWebDownloadManager').downloadManager`, fallback на `Store.DownloadManager` (той самий модуль, що юзає форк у `structures/Message.js`).
- Перевірено після рестарту: `/api/push/chats` → 26 груп (видно `Аналітика 63 = 120363423068157733`); 0 нових помилок `DownloadManager`.
- **#3 (відправка медіа В WhatsApp) — КОРІНЬ УСУНЕНО (`__x_id` патч).** Спершу пом'якшили ретраєм (`sendMediaWithRateLimit` з таймаутом `WA_MEDIA_SEND_TIMEOUT_MS`=60с + `WA_MEDIA_SEND_RETRIES`=2) — ловить рідкісні *зависання* upload. Але домінувала **швидка жорстка помилка** `"Data passed to getter must include an id property … got undefined"` (WA Web 2.3000.x, ~17.09) — ретрай не рятував. Причина (wwebjs #201921/#201923): `processMediaData()` повертає media-модель із enumerable `__x_id`, який при spread у вихідний Msg **затирає справжній MsgKey** → `getValidatedSender()` падає. Фікс: `delete message.__x_id;` після spread у `node_modules/whatsapp-web.js/src/util/Injected/Utils.js`. Тест: картинка через `/api/push/send` → `Forward sent (media) attempt:1`, без помилки.
- **Персистентність патчу:** залежність — git-форк (`Eonus21/whatsapp-web.js`), тому `patch-package` непридатний (діфить проти офіційного npm-1.34.8, дає 70КБ сміття). Замість цього — idempotent `scripts/patch-wwebjs.cjs` як `postinstall` у `package.json`: після кожного `npm install` переприкладає `delete message.__x_id;`.

## 2026-09-07 — WhatsApp «ready» не спрацьовує (WA Web 2.3000.x): перехід на форк Eonus21

- Симптом: WA-клієнт авторизувався, але не досягав `ready`; `client.sendMessage` падав на `Cannot read properties of undefined (reading 'getChat')`, Signal→WA ~60% помилок; вотчдог «session stale after 90s» зациклював QR. Причина — `whatsapp-web.js` 1.34.6 несумісний з поточним WhatsApp Web 2.3000.x (ін'єкція `WWebJS`/`Store` не піднімається; відомий баг wwebjs #127084 / #3971 «A/B testing disables module loading»).
- Пін `webVersionCache` неможливий: сумісні HTML-версії (2.2412.54, 2.3000.1017054665) видалені з `wppconnect-team/wa-version` (404), а наявні — «зламаної ери».
- **Фікс:** `whatsapp-web.js` → `github:Eonus21/whatsapp-web.js#06ee466f1694af71a026bd0e72fae5ded3316c55` (v1.34.8) — той самий форк, що вже стабільно виходить у `ready` в SWApp на цьому ж сервері. Після `npm install` + рестарту node WA виходить у `ready` за ~24с, Signal→WA/WA→Signal шлють, помилок `getChat` немає. `package.json`/`package-lock.json` оновлено.
- **Відомий побічний ефект:** форк вантажить чати ліниво → `Store.Chat.getModelsArray()` порожній → `getChatsSafe()` повертає 0 груп (live-список WA для конструктора автоматизацій). Наявні автоматизації працюють (роутинг за збереженими id). Потребує адаптації `getChatsSafe` під форк — окрема задача.
- Бекап: `package.json.bak_wwebjs`, `package-lock.json.bak_wwebjs` на сервері.

## 2026-07-27 — Фікс списку WA-чатів: getChatsSafe() обходить broken getChats() ('r')

- Симптом: у панелі "оновити список чатів" не показувало нові WA-групи (напр. щойно створену). Причина — `client.getChats()` кидав `r` (та сама поломка Meta-протоколу, що й `downloadMedia`): внутрішньо серіалізує кожну модель чату через `window.WWebJS.getChat`/`_serializeChatObj`, що падає. При збої ендпоінти віддавали старий кеш, тому нові групи не з'являлись.
- `index.cjs`: додано `getChatsSafe()` — читає `id` + назву напряму зі `Store.Chat.getModelsArray()` через `pupPage.evaluate`, оминаючи зламаний резолвер. Назва береться з `formattedTitle` → `name` → `groupMetadata.subject` → `contact.name/pushname`. Повертає об'єкти у формі `client.getChats()` (`{ id: { _serialized, user }, name }`).
- Замінено всі 4 виклики `client.getChats()` на `getChatsSafe()`: `/api/push/chats`, `/api/chats?live=1`, `/api/messenger-chats` (refresh), `prefetchChatsInBackground`.
- Перевірено: live-список повернув 24 групи (раніше 0 через `r`), нова група підтягнулась.

## 2026-07-27 — Індикатор здоров'я WhatsApp у Моніторингу (детекція "send-only" сесії)

- Передумова: після relink через QR web-сесія WhatsApp може стати "тільки надсилання" — бот шле в WA, але не приймає вхідних (fromMe:false). Явних помилок у лозі немає; єдина ознака — відсутність вхідних. Звичайний рестарт не лікує, потрібен повний скид `.wwebjs_auth` + новий QR.
- `index.cjs`: у `state` додано `waLastIncomingAt` (час останнього вхідного WA-повідомлення, оновлюється у `message_create` при `!msg.fromMe`) та `waChatsPrefetchErrors` (лічильник збоїв prefetch списку чатів, інкремент у catch `WhatsApp chats prefetch failed`). Обидва поля віддаються в `getPublicState()` / `/api/state`.
- `public/index.html`: у секції «Моніторинг» новий банер `#waHealthWarning`. Показується, коли WA `ready`, але вхідних немає ≥15 хв («send-only» підозра), або коли `waChatsPrefetchErrors ≥ 5` (деградація WA Web). Рендер у `renderState()`.

## 2026-07-16 — Авто-патч signal-cli 0.14.6 через обгортку jsonrpc2-helper (docker restart стійкий)

- `signal-cli-api-patch/Dockerfile`, `signal-cli-api-patch/jsonrpc2-wrapper.sh`: кастомний Docker-образ для `signal-cli-api` замінює `/usr/bin/jsonrpc2-helper` на wrapper-скрипт. Оригінальний бінарник (ELF) викликається першим (генерує supervisor conf), потім wrapper одразу патчить конфіг: замінює `command=signal-cli-native` на шлях до версії з `/cache`. Цей підхід виживає `docker restart signal-cli-api` — supervisor config завжди генерується wrapper'ом.
- `docker-compose.signal.yml`: замінено `image: bbernhard/signal-cli-rest-api:latest` + `entrypoint: (патч конфігу)` на `build: ./signal-cli-api-patch`. Хакнутий entrypoint-патч прибрано; volume `./cache:/cache:ro` залишився (wrapper читає звідти найновіший tar.gz).
- Деплой: на сервері `docker compose -f docker-compose.signal.yml build signal-cli-api && docker compose -f docker-compose.signal.yml up -d signal-cli-api`.

## 2026-07-15 — Фікс завантаження медіа: downloadMediaSafe() обходить broken WA internal API

- `index.cjs`: `msg.downloadMedia()` кидав `r` (та сама помилка Meta) через внутрішній виклик `msg.downloadMedia({downloadEvenIfExpensive:true})` у `Store.Msg` — Meta змінила протокол. Додана функція `downloadMediaSafe(msg)`: бере `directPath`, `mediaKey`, `encFilehash` безпосередньо з `msg._data` (Node.js сторона) і викликає `window.Store.DownloadManager.downloadAndMaybeDecrypt()` напряму, оминаючи `Store.Msg.get()` та broken resolver. Запасна конвертація base64 якщо `WWebJS.arrayBufferToBase64Async` теж кидає.
- Замінено `msg.downloadMedia()` на `downloadMediaSafe(msg)` в `forwardWaToWa()` та `forwardWaToSignal()`.

## 2026-07-15 — Фікс WA→WA пересилання: setImmediate для виходу з event handler

- `index.cjs`: `forwardWaToWa` та `forwardWaToSignal` тепер запускаються через `setImmediate()` замість прямого `await` всередині `message_create` event handler. `pupPage.evaluate()` (getChatById / chat.sendMessage / msg.downloadMedia) кидав внутрішню WA помилку `r` при виклику з обробника подій — Chrome ще обробляв CDP-подію вхідного повідомлення. `setImmediate` відкладає відправку до наступного тіку після виходу обробника, усуваючи race condition.
- `getWaChat()`: прибрано fallback до `getChats()` (він теж падав з тієї ж причини).

## 2026-07-13 — Оновлення signal-cli до 0.14.6 (фікс NullPointerException на serverGuid)

- `cache/signal-cli-0.14.6.tar.gz`: завантажено і встановлено в контейнер `signal-cli-api`. Signal сервери змінили протокол (деякі конверти без `serverGuid`), що призводило до `NullPointerException` і блокувало прийом повідомлень. 0.14.6 вийшов 13.07.2026 саме з цим фіксом.
- `restore_signal_patch.sh`: автоматично підхопить 0.14.6 при наступному рестарті (шукає найновіший файл у `cache/` через `sort -V | tail -1`).

## 2026-07-13 — Автовідновлення Signal після boot: перезапуск демона при linked=False

- `restore_signal_patch.sh`: новий крок 5 — якщо після старту `signal.linked=False` (AccountCheckException при раннього старті без мережі), скрипт перезапускає signal-cli daemon через `supervisorctl restart` і чекає до 30с відновлення.

## 2026-06-06 — Фікс дублікатів Signal при рестарті бота (persist signalSeenMessageIds)

- `index.cjs`: `signalSeenMessageIds` тепер зберігається на диск (`data/signal-seen-ids.json`) та завантажується при старті Signal-воркера. Раніше після рестарту бота (через `pkill`) Set скидався, а bridge-буфер ще містив повідомлення з останніх 5 хвилин — при другому poll вони поверталися через `?since=T-60s` і повторно надсилалися у цільовий чат. Файл записується після кожного poll-циклу де з'явились нові повідомлення; max 5000 записів.

## 2026-06-05 — Signal polling overlap: зниження ризику пропуску повідомлень із запізненою доставкою

- `signal-bridge/server.cjs`: додано 5-хвилинний буфер повідомлень (`messageBuffer`). При кожному виклику `/v1/receive` нові повідомлення зберігаються з міткою `receivedAt` (wall-clock). Обробник `/messages` тепер використовує параметр `?since=T` — повертає всі буферні записи де `receivedAt >= T` (плюс щойно отримані з черги). Старі записи видаляються автоматично. До цього `?since=` ігнорувався (`_req`), а bridge просто спустошував чергу signal-cli.
- `index.cjs`: новий параметр `SIGNAL_POLL_OVERLAP_MS` (за замовч. `60000`). Кожен поллінг запитує `effectiveSince = signalLastPollTs - SIGNAL_POLL_OVERLAP_MS` — тобто вікно завжди перекриває останні 60 секунд. Дублікати знімає вже наявний `signalSeenMessageIds`.
- Контекст: повідомлення `152.8750 / 18:01:00` з групи Лісництво 1.0 (05.06.2026) не було переслано через запізнену доставку на bridge — `sinceTs` вже просунувся вперед. З цим фіксом такі повідомлення підхоплюватимуться при наступному поллінгу.

## 2026-06-02 — Динамічна інструкція перезапуску Docker + reset_docker.sh

- `index.cjs`: додано `getEnvironmentInfo()` (ОС, шлях до проєкту `ROOT_DIR`, compose-файл, OS-залежні docker-команди) і блок `env` у `GET /api/state` (`getPublicState`). Раніше інструкція по перезапуску Docker у панелі була захардкоджена під Windows/Docker Desktop зі застарілим шляхом `D:\Armor\whatsapp-bot`.
- `public/index.html`: підказка `dockerHint` («Signal не підключається — перевірте Docker») тепер генерується з `state.env` — текст про Docker Desktop vs системний Docker та команда `cd "<шлях>" && docker compose -f docker-compose.signal.yml up -d` підставляються під фактичну ОС і шлях сервера (`applyDockerEnvToHint`).
- Додано `reset_docker.sh` (LF, у корені репо) — перезапуск Signal-контейнерів з `docker-compose.signal.yml` + перезапуск бота через `pkill -f "node index.cjs"` (systemd `Restart=always` піднімає його без sudo). Викладено на робочий стіл сервера (`~/Desktop/reset_docker.sh`).
- Інфраструктурна примітка: на `ocheret-63` passwordless sudo (`sudo -n`) для `systemctl` **недоступне** — деплой/перезапуск виконується через `pkill -f "node index.cjs"` (процес працює під `shaen`), а не `sudo systemctl restart swbot`.

## 2026-05-22…25 — Push API: прямий зворотній канал ГОІ → чат (без автоматизації)

- Додано HTTP Push API для зовнішнього сервісу (ГОІ/FastAPI): `GET /api/push/accounts` (підключені платформи + номер/ім'я), `GET /api/push/chats?platform=&refresh=&only_groups=` (список чатів з полем `type` = `group`/`contact`), `POST /api/push/send` (`{platform, chat_id, text, image_base64}` — текст і/або зображення). Документація: **`docs/PUSH_API.md`**.
- Спочатку зворотній напрямок реалізовано як `POST /api/push` (HTTP Push як джерело-flow, `sourcePlatform: 'http'`), потім **замінено на прямий `/api/push/*` без автоматизації** — ГОІ сам шле в конкретний чат. Залишки `sourcePlatform: 'http'` у whitelist (`normalizeAutomation`/`validateAutomation`) — легасі від відкинутого підходу.
- `index.cjs`: фікс перевірки готовності WhatsApp у push (`state.status`).

## 2026-05-10…16 — Signal стабільність + delay meter

- Addon `delayMeter`: чекбокс **«Додавати перехоплення»** (`includeCapture`) у вимірювачі затримки.
- `chat-directory`: технічний `manualLabel` очищується, коли з'являється людська назва; поріг `isLikelyTechnicalName` знижено до 40 символів.
- `signal-bridge`: назва групи береться також з `g.title` (Signal v2 групи).
- Signal logout: перезапуск `signal-cli-api`, щоб receive-pipeline переініціалізувався після нового лінкування.

## 2026-05-01…04 — Addon-система, моніторинг, розділення WhatsApp/Signal

- **Addon-система** в автоматизаціях: `delayMeter` (поріг у секундах + чат для алертів) і `missingMessages` (два часові вікна `time1`/`time2` з лімітами хвилин) — поля `addons` у `flows.json`.
- **Monitor**: Signal — синій, WhatsApp — зелений; час у UTC+3.
- **WhatsApp account change**: окрема дія/бейджі (об'єднано з logout в одну операцію для WA і Signal).
- **Розділення WA і Signal**: незалежний start/stop кожної платформи.
- Watchdog для WA-стану `authenticated`, але ніколи `ready`.
- Signal logout: очищення локальних даних `signal-cli` (`rm -rf .../data`) + перезапуск замість `unregister` (безпечніше для основного пристрою).
- Захист від `ENOSPC`-краху: запис логів у `try/catch` + ліміти розміру.

## 2026-04-28…30 — Chrome lifecycle, alias-pollution, Signal→WA вкладення

- **Signal → WhatsApp пересилання вкладень** (зображення).
- **Chrome/Puppeteer надійність**: вбивство orphaned-процесів за cmdline `wwebjs_auth` перед стартом, очищення локів, graceful SIGINT/SIGTERM, знищення Chrome у всіх error-path `startBot`, збереження сесії в `cleanupChromeLocks`.
- **Alias-pollution фікси (Signal)**: особисті повідомлення більше не тригерять групові flow; групові записи не зливаються через спільні UUID/учасників і не-груповий alias; декодування double-encoded Signal group ID від `signal-cli-api`; авто-резолв `sourceChatKey` без ручного втручання.
- **Адмін-ендпоінти для хірургії aliases**: `POST /api/admin/chat-directory/:key/clean-group-aliases`, `/remove-aliases`, `/set-label`.
- Чати в модалці: без авто-фетчу при відкритті, миттєва віддача з кешу (stale).
- `.env` завантажується відносно `__dirname`, а не `process.cwd()`; `flows.json`, `panel-auth.json`, `.claude/` додано в `.gitignore` (per-machine дані); QR-flow відкривається, коли Signal ще не linked.

## 2026-04-16…23 — Monitor + Docker hint + затримка підключення

- Додано сторінку **Моніторинг** (`view-monitor`) з посекундним зведенням активності по платформах.
- **Docker troubleshoot hint**: підказка при `connecting` Signal > 60 с; розумне розрізнення `timeout` vs `ECONNREFUSED` + порада зупинити конфліктний контейнер. *(2026-06-02 цю інструкцію зроблено динамічною — див. запис зверху.)*
- Виправлено 5-хвилинну затримку підключення Signal при «теплому» Docker.
- Фікс подвійного спрацювання паузи flow; решта `alert()` замінено.

## 2026-03-30 — Інсталятори та Docker (Windows)

- `install.bat` / `update.bat`: фікс кодування (ASCII), пропуск завантаження браузера Puppeteer, `npm install --no-audit` (коректний exit code).
- `setup_docker.bat`: прибрано `chcp`, примусове видалення старих контейнерів перед стартом.
- `signal-cli-api`: прибрано зовнішній порт `8080` з контейнера.

## 2026-03-26 — Signal chat refresh: таймаут `/chats` + статус результату в модалці

- `index.cjs`: для `fetchSignalChats()` додано окремий конфігурований таймаут `SIGNAL_CHATS_TIMEOUT_MS` (default 90000), щоб `GET /api/signal/chats/refresh` рідше падав на повільному bridge.
- `public/index.html`: після кнопки `Оновити` в модалці flow тепер показується підсумковий статус під полем (`Оновлення завершено: N чатів`, або частковий успіх з попередженням про недоступний live refresh).
- `index.cjs`: додано debug endpoint `GET /api/chats/debug-resolve?platform=signal&chatKey=...` для діагностики мапінгу `chat-directory -> signal-chats-cache` (aliases, нормалізовані ключі, матчі по id/назві).

## 2026-03-25 — Кеш списків чатів для меню + refresh по кнопці

- Додано `GET /api/messenger-chats?platform=signal|whatsapp` з файловим кешем у `data/signal-chats-cache.json` та `data/whatsapp-chats-cache.json`.
- Панель (`public/index.html`, `loadChatsForPlatform`) будує меню WA/цільових чатів із кешу; кнопка `Оновити` викликає `refresh=1` та примусово оновлює кеш із месенджера.
- Для Signal скориговано визначення `chatType` у каталозі й фільтрацію «лише групи», щоб групи не зникали через хибну класифікацію.

## 2026-03-24 — Signal picker: пріоритет підписів + збереження назви + manualLabel у каталозі

- Панель (`public/index.html`): для чіпа та dropdown порядок підпису — **`manualLabel`** (каталог) → **`sourceChatRefs[0].name`** з flow (спочатку редагований, потім будь-який з тим самим `sourceChatKey`) → **`resolvedName`** з API; пошук ураховує об’єднаний підпис; якщо рядка немає в API — **синтетичний рядок** з назви flow; при збереженні передається `sourceChatRefs: [{ id: sourceChatKey, name: … }]` з людською назвою для бекенду.
- `normalizeAutomation` (Signal + `sourceChatKey`): `sourceChatRefs[0].name` = `manualLabel || панель || старе ім’я || resolvePanelResolvedName || displayName || primary` — не підміняє людську назву на UUID, якщо вона вже є.
- `chatDirectory.js`: **`setManualLabelIfEmpty(chatKey, label)`** — якщо в каталозі порожній `manualLabel`, після збереження flow підставляється прийнятна людська назва (не UUID / signal-group / довгий номер).

## 2026-03-24 — Панель: Signal source picker з `/api/chats?platform=signal`

- Форма flow (`public/index.html`): джерело Signal — autocomplete з каталогу; завантаження **`GET /api/chats?platform=signal`**; у рядку опції: **resolvedName**, підказка **Тип: особистий/група**, **Остання активність**; без прев’ю повідомлення в списку; збереження **`sourceChatKey`** (як раніше); чіп при відкритті з існуючим ключем + fallback назви з flow refs; помилки API — `#flowSourcesStatus` + рядок у dropdown; порожній каталог — пояснювальний текст; aliases лише в «Додатково (debug)».

## 2026-03-24 — `GET /api/chats`: каталог для панелі + `live=1` для bridge/WA

- За замовчуванням `GET /api/chats` читає **лише Chat Directory**: поля `chatKey`, `platform`, `chatType`, `displayName`, `manualLabel`, **`resolvedName`** (`resolvePanelResolvedName`, без `aliases` у відповіді), `lastSeenAt`, `lastMessagePreview`; сортування за `lastSeenAt` спадно; `listAllChatsSortedByLastSeen(platform)`; без `platform` — усі платформи; невідомий `platform` — **400**; `limit` опційно (1…10000). Стару поведінку (WA / Signal bridge) — **`live=1`**.
- Лог каталогу: **`[API] /api/chats platform=signal count=XX`** (або `platform=all`).

## 2026-03-24 — Signal source: `sourceChatKey` routing + picker / resolve-source

- `flowMatchesMessage`: якщо є `sourceChatKey`, збіг лише після `chatDirectoryStore.findChatByMessage(message)` і `entry.chatKey === flow.sourceChatKey`; логи `[ROUTING] matched by sourceChatKey` / `[ROUTING] sourceChatKey mismatch` з `flowName`, `sourceChatKey`, `resolvedChatKey`, `resolvedDisplayName`. Без ключа — як раніше alias-матчинг.
- `GET /api/chat-directory/resolve-source?flowId=`: для старих flow без `sourceChatKey` — резолв ключа з aliases проти каталогу; UI префілить пікер.
- Міграція `inferSignalSourceChatKeyFromDirectory`: після виведення ключа заповнює порожні `sourceChatIds` / `sourceChatRefs` з запису каталогу.
- Панель (`public/index.html`): після `loadChats` виклик `resolve-source`, бінд `<details id="flowSourceSignalAdvanced">` → оновлення debug aliases; чіп джерела шукає підпис і в повному recent-списку (не лише у відфільтрованому пошуком).

## 2026-03-24 — Signal routing: ROUTER CHECK + debug fallback flow

- `findSignalFlowByIncomingCandidates`: лог `[ROUTER CHECK]` (`text`, `chatId`, `platform`, `flowsCount`); якщо жоден signal-flow не матчиться за джерелом, використовується запис `debug_signal` з `debugCatchAllSignal: true` (див. `data/flows.json`), ціль — той самий `targetChatId`, що й у основному flow (замініть за потреби).

## 2026-03-24 — Chat Directory: діагностика skip / тимчасово лише Signal

- Логи skip: `[CHAT-DIR] skipped message` з `platform`, `reason` (`empty_text`, `text_too_short`, `not_signal_platform`, `old_message`, `system_message`), `chatId`, `senderId`, `text` (до 40 символів), `textLength`.
- Логи create/update: додано `platform` та `preview` (до 40 символів).
- Тимчасовий gate: `upsertChatFromMessage` обробляє лише `platform === "signal"` (константа `SIGNAL_ONLY_UPSERT` у `chatDirectory.js`); WhatsApp не оновлює каталог, доки gate увімкнено.

## 2026-03-24 — Chat Directory: лише змістовні повідомлення

- `upsertChatFromMessage`: пропуск (без зміни каталогу) для `isEmptyMessage`, порожнього/короткого тексту (менше 2 символів), незмістовних системних рядків (`isMeaningfulMessage`), повідомлень старіших за 24 год від `sentAt`; лог `[CHAT-DIR] skipped message (not meaningful)` з полем `reason`.

## 2026-03-24 — Chat Directory (backend intake)

- `src/chat-directory/chatDirectory.js`: спрощений модуль з `loadChatDirectory` / `saveChatDirectory` (файл `data/chat-directory.json` як `{ entries: [...] }`), допоміжні `isGroupAlias`, `detectChatTypeFromAliases`, `generateNextChatKey`, `findChatByCandidates`, `mergeAliases`, `listRecentChats(platform, limit)`; upsert логує `[CHAT-DIR] created new chat` / `updated existing chat` з `chatKey`, `chatType`, `aliasesCount`.
- Після нормалізації Signal-повідомлень (`normalizeSignalMessages`) викликається `upsertChatFromMessage` до routing; дубльований upsert у `processSignalIncomingMessage` прибрано. WhatsApp intake лишає upsert у `message_create` до match flow (routing не змінювався).

## 2026-03-24 — 1.0: реліз після фіксації змін

- Версія збірки: `VERSION` **1.0**, `package.json` / `package-lock.json` — **1.0.0**.
- У зведення включено Chat Directory layer, роутинг через `sourceChatKey`, API `GET /api/chat-directory/recent` та Signal source picker у панелі (обрання джерела за recent-записами без raw aliases в основному UI).

## 2026-03-23 — Signal link стабілізація (bridge-first)

- Додано endpoint `GET /api/chat-directory/recent` для отримання recent-чатів із chat-directory за платформою (`signal`/`whatsapp`) у безпечному UI-форматі без aliases за замовчуванням; aliases повертаються лише в debug-режимі (`?debug=1`).
- Модалка автоматизацій (`public/index.html`) для `sourcePlatform=signal` тепер використовує source picker із recent chat directory записів (`chatKey`) замість ручної роботи з raw aliases/ID.
- Для source picker Signal у dropdown додано картку чату: назва (`manualLabel/displayName`), платформа, тип (`direct/group`), `lastSeenAt`, короткий preview останнього повідомлення.
- При збереженні Signal-flow панель передає `sourceChatKey`; бекенд зберігає його в flow і використовує chat-directory для резолву джерела (backward compatibility з aliases збережено).

- Додано окремий backend-модуль каталогу чатів `src/chat-directory/chatDirectory.js` з персистентним форматом `data/chat-directory.json` (`entries[]` + `chatKey`), де внутрішній ключ чату не залежить від сирих Signal UUID/phone.
- У каталозі реалізовано API: `loadChatDirectory`, `saveChatDirectory`, `upsertChatFromMessage`, `findChatByMessage`, `addAliasesToChat`, `listRecentChats`; додано автоматичну міграцію legacy-формату `platform -> { chatId: name }`.
- Routing оновлено до режиму сумісності: якщо у flow є `sourceChatKey` — match виконується через aliases відповідного запису з chat-directory; якщо `sourceChatKey` відсутній — лишається fallback на aliases (`buildFlowAliases`).
- Для вхідних Signal/WhatsApp повідомлень додано авто-upsert у chat-directory до routing, щоб aliases накопичувалися з реального трафіку.
- Додано логи: створення нового запису chat-directory, merge нових aliases, та окремий лог успішного match по `sourceChatKey`.

- Додано діагностичний режим `SIGNAL_RAW_CAPTURE=1`: усі вхідні сирі Signal events пишуться в `logs/signal_raw.ndjson` (NDJSON, по одному JSON-рядку), включно з дубльованими полями `chatId`, `chatCandidates`, `message`, `sender`, `groupInfo`. Захоплення виконується до routing/filtering і не блокує сервіс при помилках файлу.
- Проведено структуризацію Signal-контуру в `index.cjs` без зміни поведінки: виділено явні функції `signalHealthCheck()`, `signalLinkedCheck()`, `fetchSignalChats()`, `fetchSignalMessages()`, `sendSignalMessage()`, `normalizeSignalMessage(raw)`; polling `/messages` переведено на новий intake-виклик.
- Для спрощення прив’язки source-чатів Signal додано список “нещодавно активних чатів” у state (`signal.recentIncomingChats`): у модалці `Звідки надсилати` ці чати підмішуються на початок списку, щоб вибирати джерело без ручного пошуку `chatId` у логах.
- Додано прапорець `AUTO_SIGNAL_SOURCE_AUTOREMAP` (за замовчуванням `0`). У стандартному режимі source-чати Signal не ремапляться автоматично, щоб пересилання було строго з чату, обраного користувачем у налаштуваннях automation.
- `Налаштування -> Безпека` спрощено до 2 полів (`Логін`, `Пароль`). Якщо обидва поля порожні, авторизація панелі вимикається (вхід без логіна/пароля); якщо заповнений лише один — повертається валідаційна помилка.
- Реалізовано dual-id/aliases структуру для Signal-джерел у flow: `sourceChatRefs[]` тепер зберігає `aliases[]`, а match вхідних Signal повідомлень виконується по alias-набору (а не лише по `sourceChatIds`).
- Додано міграцію старих flow-записів до alias-формату та розширено авто-ремап: при збагаченні/перемапі Signal-джерел формується повний alias-набір (`group.*`, raw-id та відомі варіанти з chat-directory).
- Змінено політику старту Signal: автоперелінкування за замовчуванням вимкнено (`AUTO_SIGNAL_RELINK_ON_SERVICE_START=0`). На старті виконується лише `linked`-перевірка з ретраями; якщо linked не підтверджено — лог-попередження, а перелінкування лишається ручним.
- Виправлено UX-статуси завантаження чатів у модалці automation: повідомлення тепер показуються окремо під полями `Звідки`/`Куди` відповідно до їхньої платформи (Signal/WhatsApp), без хибного тексту про Signal під WhatsApp-полем.
- Додано персистентний каталог чатів `data/chat-directory.json` (`chatId -> назва`) для WhatsApp і Signal; він оновлюється при `GET /api/chats` та фоновому prefetch.
- Під час збереження/міграції автоматизацій `sourceChatRefs`/`targetChatRef` тепер збагачуються назвами з каталогу чатів; у UI довгі технічні ID більше не показуються як fallback (показується `Невідомий чат`).
- Підвантаження чатів запускається у фоні одразу після старту сервісу (auto-init) і після готовності WhatsApp-сесії, без блокування інтерфейсу.
- Після фонового prefetch додано авто-збагачення `flows.json`: існуючі `sourceChatRefs`/`targetChatRef` оновлюються людськими назвами з `chat-directory`, щоб у картках/модалці не лишалися старі `group.*`-лейбли.
- Захист від деградації назв: технічні `id`-подібні лейбли (`group.*`, UUID, `name===id`) більше не перезаписують людські назви в `chat-directory`, а у flow refs такі лейбли ігноруються.
- Додано авто-ремап Signal source chat IDs: після фонового prefetch і при `no matching source chat` система пробує співставити `sourceChatRefs.name` з актуальним `chat-directory` і автоматично оновлює `sourceChatIds` у `flows.json`.
- Модалка редагування автоматизації тепер миттєво показує вже збережені source/target чати (чіпси з конфіга) до завершення фонового `loadChats`, щоб не було враження порожнього вибору під час довгого завантаження Signal чатів.
- Додано авто-ініціалізацію при старті сервісу: бот запускається автоматично (`AUTO_START_BOT_ON_SERVICE_START=1` за замовчуванням).
- Для Signal додано авто-початок перелінкування при старті (`AUTO_SIGNAL_RELINK_ON_SERVICE_START=1`): якщо акаунт ще не linked, бекенд автоматично генерує QR і віддає його в `state.signal.qrDataUrl` для миттєвого показу в UI.
- Виправлено крихкий match Signal source chat після relink: вхідні повідомлення тепер містять `chatCandidates`, а маршрутизація в `index.cjs` матчує за набором ID-кандидатів (`group.*` і raw-id), щоб різні формати ID не ламали flow.
- `Налаштування -> Безпека`: додано форму керування доступом до панелі (логін/пароль) з API `POST /api/panel-auth/settings`; дані авторизації зберігаються у `data/panel-auth.json` і мають пріоритет над `.env`.
- Оновлено стилі вкладок у блоці інтеграції: візуально оформлено як tab-панель (активна вкладка з верхнім акцентом), а не як набір кнопок.
- Flows зберігають `sourceChatRefs[]` і `targetChatRef` (`id + name`) у `data/flows.json`, щоб назви чатів відображались миттєво при відкритті автоматизації, навіть до завершення фонового `loadChats`.
- UI автоматизацій використовує назви з конфігурації як пріоритетне джерело (`chatId -> name`), а live-список чатів — як fallback.
- Для діагностики Signal-маршрутизації додано логи `Signal messages fetched` і `Signal message ignored: no matching source chat` (throttled) з `chatId` та переліком налаштованих `sourceChatIds`.
- Backend `POST /api/signal/link`: прибрано небезпечний автоматичний fallback на `docker exec signal-cli link` за замовчуванням, щоб не видавати QR з нестабільного сценарію лінкування.
- Додано керований fallback тільки через env-прапорець `SIGNAL_LINK_ALLOW_DOCKER_FALLBACK=1` (використовувати лише для діагностики).
- Якщо `signal-bridge /link` повертає невалідний payload або помилку, API тепер повертає `502` з явним повідомленням для перевірки `signal-bridge` / `signal-cli-api`.
- Панель `Інтеграція -> Signal`: додано діагностику `bridge /link` (поля `Останній /link` і `Помилка bridge /link`) без потреби дивитись `docker logs`.
- `signal-bridge`: новий endpoint `GET /linked` (перевірка, чи зареєстрований `SIGNAL_ACCOUNT_NUMBER` у `signal-cli-api /v1/accounts`).
- Панель `Інтеграція -> Signal`: додано індикатори `Прив'язано акаунт` і `Перевірка linked`; бекенд перевіряє статус лінку періодично.
- Панель `Інтеграція -> Signal`: додано авто-попередження, якщо після генерації QR стан `linked` лишається `false` понад 30 секунд.
- Docker Signal stack: `signal-cli-api` переведено в `MODE=normal` для стабільнішого лінкування пристрою через QR на актуальних версіях Signal.
- Зменшено ризик хибного алерту лінкування: прибрано фоновий частий polling `linked` у бекенді, додано `GET /api/signal/linked-check` для on-demand перевірки після скану QR; алерт у UI тепер показується після 45с і лише при явному `linked=false`.
- Панель `Інтеграція -> Signal`: додано status-badge підключення (`connected` / `not linked` / `checking`) за аналогією з WhatsApp.
- Зменшено шум логів Signal: повторні помилки `linked status check failed` і `polling failed` тепер логуються з throttling (не частіше разу на 60с); polling `/messages` не викликається, поки `linked !== true`.
- Стабілізація `POST /api/signal/link`: під час генерації QR тимчасово зупиняються linked/poll перевірки, таймаут на `/link` збільшено до 90с, додано один автоматичний retry при тимчасовому lock/timeout.
- `POST /api/signal/link`: прибрано довге очікування до ~3 хв. Тепер таймаут запиту до bridge ~35с, retry виконується лише для не-timeout помилок, а при паралельному натисканні повертається `409` (one-request-at-a-time).
- UI Signal: під час генерації QR блокуються обидві кнопки (`Увійти (QR)` і `Оновити QR`), щоб уникнути паралельних `link` запитів.
- `POST /api/signal/link`: відновлено більш надійний режим для повільних інстансів Signal — таймаут винесено в `SIGNAL_LINK_TIMEOUT_MS` (за замовчуванням 120с), retry знову виконується також при timeout.
- `POST /api/signal/link`: додано preflight `GET /health` (6с) перед генерацією QR. Якщо bridge недоступний (наприклад Docker Desktop зупинений), API повертає швидку і явну помилку замість довгого очікування.
- `signal-bridge`: для `/chats`, `/messages`, `/send` додано авто-визначення активного акаунта через `GET /v1/accounts` (з кешем 30с), щоб працювало навіть коли фактичний linked-акаунт не збігається з `SIGNAL_ACCOUNT_NUMBER`.
- `signal-bridge /messages`: повертає деталі `body` від signal-cli-api при помилці (краща діагностика 500/timeout).
- Підвищено таймаути для повільного Signal API: `index.cjs` (`/linked`, `/messages`) і `signal-bridge` (`/v1/accounts`, `/v1/contacts`, `/v1/groups`, `/v1/receive`) тепер працюють із довшими timeout, щоб уникати хибних 500/timeout у стані linked.
- `signal-bridge /chats`: запит контактів тепер пріоритетний (групи — best-effort з коротшим timeout), щоб список чатів повертався навіть при повільному `/v1/groups`.
- `index.cjs`: додано guard від накладання паралельних poll-запитів Signal (`signalPollInFlight`), щоб не створювати lock storm у signal-cli-api.
- `GET /api/chats?platform=signal` у `index.cjs`: збільшено таймаут виклику bridge `/chats` до 120с, щоб модалка автоматизації не падала з `timeout of 30000ms exceeded` на повільних інстансах Signal.
- `index.cjs` (WhatsApp/Puppeteer): додано авто-пошук системного Chrome/Edge на Windows і підтримку `CHROME_EXECUTABLE_PATH`, щоб уникати падіння bundled Chromium (`Invalid file descriptor to ICU data received`).
- UI Signal login: якщо акаунт вже `linked=true`, кнопка `Увійти (QR)` тепер питає підтвердження перед перелінкуванням (щоб не створювати враження, що потрібно логінитись при кожному запуску).
- UI автоматизацій: додано статус завантаження/помилки чатів Signal та retry-поведінку (довший timeout, повторна спроба), щоб список джерел не залишався "тихо порожнім" на повільному Signal API.
- UI Signal: кнопка `Увійти (QR)` динамічно перейменовується в `Перелінкувати`, коли `linked=true`.
- Стабілізація WhatsApp startup: додано `WA_LAUNCH_TIMEOUT_MS` і `WA_PROTOCOL_TIMEOUT_MS`, а також одноразовий retry `client.initialize()` з більшими таймаутами при `Page.navigate timed out`.
- `GET /api/chats?platform=signal`: додано фільтр `only_groups` (як і для WhatsApp); у панелі за замовчуванням показуються лише групи для обох платформ.
- Backend журнал: щохвилини пишеться `Minute activity` з дельтами і загальними лічильниками (`received/accepted/ignored/posted/sent/errors`), щоб бачити прогрес обробки в реальному часі.
- Панель `Інтеграція -> Загальні`: додано mini-віджет “Активність за останню хвилину” (received/accepted/ignored/posted/sent/errors) з timestamp останнього оновлення.
- `Minute activity` лог доповнено причинами `ignored` за хвилину (`ignoredReasonsMinute`) і накопиченим підсумком причин (`ignoredReasonsTotal`) для швидкої діагностики, чому повідомлення не проходять у маршрутизацію.
- Модалка автоматизацій: список джерел отримав пошук + чіпси вибраних чатів (швидше працювати з великим переліком Signal-чатів).
- Завантаження чатів у модалці оптимізовано: кеш на 5 хв, при відкритті форми використовується кеш, примусове оновлення — лише кнопкою `Оновити`.
- Перероблено UX вибору чатів у модалці: залишено 2 поля (`Звідки надсилати`, `Куди надсилати`) у форматі chat-picker з чіпсами всередині поля і випадаючим списком пошуку.
- `signal-bridge /chats`: за замовчуванням приховуються технічні Signal ID без читабельної назви (UUID/короткі числові), щоб список джерел був чистішим. Додано env-прапорець `SIGNAL_INCLUDE_TECHNICAL_IDS=1` для повернення повного сирого списку.
- Діагностика маршрутів Signal: у статистику додано причину `signal_no_flow_match` (раніше unmatched Signal повідомлення не потрапляли в `received/ignored` і це ускладнювало аналіз).
- KPI/`Minute activity` переведено на облік тільки релевантних джерел: `received` тепер рахує повідомлення лише після match на source chat flow (або `.env` SOURCE_CHAT), щоб статистика не змішувалась із сторонніми чатами.

---

## 2026-03-23 — 0.6: Signal QR login

- Панель: вкладка **Інтеграція → Signal** отримала кнопку **«Увійти (QR)»** і QR-картинку.
- Backend: додано endpoint **`POST /api/signal/link`**, який запускає `signal-cli link` у контейнері `signal-cli-api` і повертає `uri` та `qrDataUrl`.

## 2026-03-23 — 0.5: основа Signal + новий селектор напрямку

- Панель: напрямок тепер задається двома випадаючими меню `Звідки` і `Куди` (WhatsApp/Signal -> WhatsApp/Signal/FastAPI) зі стрілкою між ними.
- Форма автоматизації: поля перейменовано на `Звідки надсилати` і `Куди надсилати`; блоки вибору чатів динамічно перемикаються за платформою.
- Додано сторінку `Налаштування` з контейнером `Налаштування чатів`: `Показувати ID` (off за замовчуванням) і `Показувати у WhatsApp лише групи` (on за замовчуванням).
- API `GET /api/chats`: додано параметри `platform` і `only_groups`; для `platform=signal` повертається список із Signal bridge API (`GET /chats`).
- Backend: у flow додано поля `sourcePlatform` / `targetPlatform`; маршрут визначається за платформами, з міграцією легасі `direction` (`wa_*`).
- Signal transport: polling `GET /messages` та надсилання `POST /send`; підтримано маршрути `Signal -> WhatsApp`, `Signal -> FastAPI`, `Signal -> Signal`, а також `WhatsApp -> Signal` (текст).
- Версія: `VERSION` 0.5, `package.json` 0.5.0.

---

## 2025-03-22 — 0.4: WA→WA та медіа

- Напрямок **WhatsApp → WhatsApp** (`direction: wa_wa`): поле **цільовий чат** (`targetChatId`), без FastAPI; фільтри ключових слів/частот як раніше.
- Прапорець **«Пересилати зображення з повідомлення»** (`sendAttachments`): для WA→WA — пересилання медіа з підписом; для WA→FastAPI — додаткове пересилання зображення в цільовий чат (у т.ч. якщо з бекенду 0 `actions`, але є медіа та `#go`).
- Панель: вибір напрямку, цільовий чат для WA→WA, знято обмеження «легасі» на редагування/дублювання/паузу для `wa_wa`.
- Версія **0.4** / `package.json` **0.4.0**.

---

## 2025-03-22 — етап 3 (фільтри)

- **Фільтри тексту та частот** для кожної автоматизації: поля `keywords` та `frequencies` у `data/flows.json`; токени розділяються комою, крапкою з комою, новим рядком або `;`. Хоча б одне поле має містити токени; збіг — підрядок у **повному тексті** повідомлення (без окремої нормалізації). Якщо заповнені обидва поля — умова **АБО** між ними. Якщо в **будь-якому** полі є токен `*` — фільтри для цього запису не застосовуються (пересилання як раніше без відсіву).
- Режим лише `.env`: змінні **`SOURCE_FILTER_KEYWORDS`**, **`SOURCE_FILTER_FREQUENCIES`**; якщо обидві порожні — поведінка як `*` (усі повідомлення з `SOURCE_CHAT`).
- Міграція: старі записи з порожніми обома полями отримують `keywords: "*"`.
- Панель: увімкнені поля в модалці; підказки; рядок підсумку фільтрів на картці.
- Версія **0.3** / `package.json` **0.3.0**.

---

## 2025-03-22 (пізніше)

- Автоматизації: поле **`paused`** у `data/flows.json`; на паузі повідомлення не маршрутизуються (ігнор у `message_create`). Валідація конфлікту джерел лише між **активними** записами (на паузі можна дублювати з тими самими чатами).
- API: **`POST /api/flows/:id/duplicate`** (копія з `paused: true`, відкриття форми в UI), **`POST /api/flows/:id/pause`** (перемикач паузи з перевіркою конфліктів при «запуску»).
- **`GET /api/chats`:** лише групи — id закінчуються на **`@g.us`**.
- Панель: картки автоматизацій — **іконки** дублювати · пауза/запуск · редагувати · видалити; підпис **«Пауза»**; перемикач **«Показувати ID чатів»** (localStorage `wb_showChatIds`), за замовчуванням у списку джерел і в картці — **назви**, ID опційно.
- Версія: **`VERSION` 0.2**, `package.json` **0.2.0**.

---

## 2025-03-22

- Документація інжесту: **`docs/FASTAPI_INGEST.md`** (узгодження з `radio_63ombr/docs/BOT_INGEST_API.md`); поля `flow_id` / `flow_name` лише для бота; пояснення **`#go`** та **`allow_send`** (безпека на тестах).
- **`index.cjs`:** не викликати FastAPI, якщо після префікса **порожній `text`** або немає `message_id`; логування тіла відповіді при помилках HTTP; окремий `try/catch` навколо `postToFastAPI`.
- Версія проєкту: **`VERSION` = 0.1**; правило релізів — після кожного завершеного етапу додавати **+0.1**; `package.json` узгоджено як **0.1.0**.
- Файл **`VERSION`** у корені; версія читається при старті, передається в `GET /api/state` та `/api/panel-auth/me`, показується зліва знизу в сайдбарі та на `login.html`.
- `docs/PROJECT.md`: підрозділ **«Етап 1 — інтеграція WhatsApp (критерії завершення)»** — фіксація приймання першого етапу (панель, QR, вихід, скидання, відновлення після зупинки).
- Автоматизації **WA → FastAPI**: кілька чатів-джерел на запис (`sourceChatIds`), endpoint і чат для `actions` — з `.env` (`FASTAPI_URL`, `TARGET_CHAT`). Міграція старих `flows.json` (поле `sourceChatIds`, `wa_rer` → `wa_fastapi`).
- Веб-панель: обов’язковий вхід за `PANEL_USER` / `PANEL_PASSWORD` (`/login.html`, cookie-сесія), кнопка «Вийти з панелі». Залежність `cookie-parser`.
- UI автоматизацій: розділи як у референсі; активні лише назва та мультивибір джерел; інші поля вимкнені до наступних етапів.
- `docs/PROJECT.md`: додано розділ **«Принципи архітектури»** (транспорт vs RER, еволюція функцій, стек панелі).
- Панель: трьохколонковий layout (референс S-Wapp), розділи **Інтеграція** та **Потоки**; модальне вікно створення/редагування потоку; список чатів з `GET /api/chats` (після готовності клієнта).
- Потоки зберігаються в `data/flows.json`; CRUD `GET/POST/PUT/DELETE /api/flows`. Напрямки: `wa_wa` (пересилання в інший чат), `wa_rer` (POST на FastAPI + відповіді в обраний чат). Якщо потоків немає — використовується колишня логіка `.env` (`SOURCE_CHAT` / `TARGET_CHAT` / `FASTAPI_URL`).
- Підключено Git: `git init`, початковий коміт. Додано `.gitignore` (сесія WA, кеш, `logs/`, `node_modules/`, `.env`) та `.env.example` як шаблон без секретів.
- Додано вступну документацію: `docs/PROJECT.md` (структура, змінні середовища, правила), цей файл `docs/CHANGELOG.md` для подальших правок.

---

<!-- Нова запис додавати зверху під заголовком дати, наприклад:

## 2025-03-23

- Опис зміни (`index.cjs`, `public/index.html`).

-->
