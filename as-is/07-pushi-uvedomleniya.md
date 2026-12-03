# 07. Пуши и уведомления — как есть

> Срез: 2026-09-17, **обновлено 2026-09-19** (новый повод: ПЭП-код подписи
> закрывающего документа — SZ-055) и **2026-09-22** (дельта 21.09: per-device
> темы SZ-069, email-канал о заказах закрыт решением владельца). Рабочая заметка
> (класс W), не канон. Формат — [README](README.md).
> **Актуализация 2026-09-29** (T-009, merge `ed3478b2`): пуши клиенту на
> accepted/ready добавлены; `push:prune-dead` в планировщике (F-073) —
> разделы «Поводы» и «Кандидаты» ниже переписаны.
> **2026-11-17** (дельта 18.10–17.11: A-1 — очереди ботов, статус алертов —
> раздел ниже).

## Дельта 18.10–17.11 (очереди ботов, статус алертов)

- **A-1 (15.11, core PR#42 `42da82b` — staging, session 127):** уведомления
  мерчанта о заказе через боты MAX/Telegram — **очередные листенеры**
  (`NotifyMerchantOnOrderPlacedViaMaxBot` /
  `NotifyMerchantOnOrderPlacedViaTelegramBot` — `implements ShouldQueue`;
  зависимости создаются внутри handle(), сериализуется только событие
  OrderPlaced с Order — тот же путь, что у очередного push-листенера;
  регистрация автодисковери не менялась, ListenerRegistrationTest 5/9).
  Таймауты внешних HTTP: `MaxBotApiClient::sendMessageToUser` —
  connectTimeout(2)/timeout(5); `TelegramBotApiClient::newRequest()` — те
  же 2/5 с (long-poll getUpdates переопределяет — 10/longPoll+10). Тест
  `NotifyMerchantOrderPlacedBotsTest` (Queue::fake + Http::fake).
  Синхронный внешний HTTP в запросе покупателя закрыт; деплой — без
  доп. шагов (очередь database/Horizon уже обслуживает).
- **Оповещения мониторинга — без изменений:** заглушены с 15.10
  (RES-017; Alertmanager silence + Kuma отвязаны); Prometheus-хаб стоял на
  CHUWI — **станция снята с дежурства 03.11** (CI переехал на fonotext
  t-ai); судьба хаба/алертов после снятия станции и MAX-нотифера
  здоровья — ⚠️ непроверено (внешний агент не проверял; возврат
  оповещений — решение владельца, restore по RES-017).
- **Демо-телеметрия (19–20.10, core):** сид демо-каталога — статус в
  Redis + `GET /api/v1/dev/demo-catalog-status` (наблюдение демо-контура,
  не пользовательские уведомления).
- `orders:remind-new` (каждую минуту), WebPush, партнёрские каналы — без
  изменений за дельту.

## Что это

Все уведомления исходят из **core** (события `OrderPlaced` / `OrderStatusChanged`).
Каналы: WebPush клиенту и точке, email клиенту, боты MAX/Telegram точке,
партнёрские каналы (email/webhook/sms). Из b2b-канбана пуши напрямую не ходят —
только через мост в core.

## WebPush клиенту и точке

- Ключи: `PUSH_VAPID_*` в core (config/push.php:28–34); клиент берёт публичный
  ключ из `GET /v1/push/public-key` (routes/api.php:310) — `VITE_VAPID_*` не используется.
- Подписка в app — только вручную: «Настройки → Уведомления» (тумблер —
  ProfileModule.vue:266–287) → permission → `pushManager.subscribe` →
  `POST /v1/push/subscriptions` (use-push-notifications.ts:54–122). Матрица
  состояний вкл. iOS-ограничение «добавить на экран Домой» (push-helpers.ts:6–18).
- Отправка: `PushNotificationDispatcher` (без VAPID — честно молчит + warning,
  :94–108) → job на каждый endpoint (`SendWebPushJob`, tries=3, backoff 30/120);
  410/404 → подписка удаляется. Мёртвые подписки: error_count ≥ 5 или expires_at
  (PushSubscription.php:73–80).
- Тексты (PushPayload.php): клиенту «Заказ #N — {статус}» → `/profile/orders/{id}`;
  точке «Новый заказ #N» → `/cabinet/msp/orders/{id}` (requireInteraction,
  вибрация); «Заказ #N ещё не принят» — напоминание; отмена — точке.
- Клик по пушу: push-sw.js фокусит/открывает клиент и шлёт `push-navigate`
  (мост в роутер — main.ts:39).
- Напоминания о непринятых заказах: `orders:remind-new` **каждую минуту**
  (routes/console.php:11–13), окна `PUSH_REMINDER_DELAY_MINUTES=2` …
  `PUSH_REMINDER_MAX_MINUTES=60` (RemindNewOrdersCommand.php:42–47).
- Чистка мёртвых подписок: `push:prune-dead` **в планировщике с 29.09** (daily,
  F-073; ранее была только чистка при отправке; routes/console.php:5–15).

## Per-device темы (SZ-069, дельта 21.09 — в staging)

- Миграция `push_subscriptions.topics` (jsonb; **NULL = включено всё** — старые
  подписки ничего не теряют, обратная совместимость).
- `PushSubscription::accepts(?string $topic)`: payload без темы (служебные,
  ПЭП-коды) доставляется всегда; `PushPayload::topic` — `order_status`
  (клиентские статусы) / `orders` (новый заказ, напоминания, отмена — точке);
  неизвестная тема = исключение (каталог `PushTopicCatalog.php`, core staging).
- `PushNotificationDispatcher::pushToUserIds` фильтрует подписки по теме —
  клиент получает пуши только на устройства, где тема включена (решение
  владельца 21.09: «строго по настройкам в профиле, на устройства»).
- API: `GET /v1/push/subscriptions` (каталог тем + список своих устройств),
  `PATCH /v1/push/subscriptions/{id}` (topics: null|список; `[]` = выключено
  всё кроме служебных; чужая подписка — 404).
- App: экран управления темами в настройках (SettingsSheet.vue:67–79,
  use-push-notifications.ts); уведомление о новом заказе для точки в app +
  звук нового заказа «как у Яндекса» (решение владельца 21.09).
- Пуши точки включаются у входящего в кабинет + дублёр в канбане b2b
  (SZ-069 виджет, b2b `4538ece`).

## Email клиенту

- Письма: OrderCreatedMail («Заказ №N принят»), OrderStatusChangedMail,
  NewDeviceLoginMail, EmailVerificationMail, PartnerOrderNotificationMail —
  все ShouldQueue, кроме партнёрского.
- Диспетчер с дедупликацией: `insertOrIgnore` по dedupe_key → 0 строк = не шлём
  (EmailNotificationDispatcher.php:36–55); клиенту — только verified email.
- Лог: таблица `email_notification_logs` (plural); в миграциях есть дубль
  `email_notification_log` (singular) — **не используется** (модель без `#[Table]`
  идёт по конвенции — EmailNotificationLog.php:26–34).
- Дайджестов нет.

## Боты (уведомления точке)

- MAX: 3 бота — otp «Лови», orders «Новый заказ», support «axiiom»
  (config/maxbots.php:29–59). Вебхук `POST /bots/max/{bot}/webhook/{secret}`
  (секрет hash_equals, иначе 403); long-poll воркера для MAX в docker НЕТ.
  Входящие команды: «статус 123 готов» (:69–75).
- Telegram: 3 бота — otp @loviiru_bot, orders @lovii_pay_bot, support @axiiomru_bot
  (config/telegrambots.php:30–66). Вход — **long-poll воркеры** (вебхук недоступен
  хостингу): docker-сервисы telegram-poller-otp/-support/-orders; исход через
  прокси (`TELEGRAM_HTTP_PROXY`, staging squid 172.17.0.1:3128 —
  TelegramBotApiClient.php:211–227).
- Точке шлются: новый заказ (MAX+TG), каждая смена статуса (MAX+TG), отмена
  (пуш + боты). Всё best-effort (ошибка не валит переход).

## Партнёрские каналы (email / webhook / sms)

- Таблица `partner_notification_channels` (secret зашифрован AES-256-CBC общим
  ключом core/b2b — PartnerNotificationChannel.php:44); управляются в b2b
  (PartnerNotificationChannelResource: форма channel/target/events/is_active).
- Роутер core: активные каналы → job на канал (PartnerNotificationRouter.php:14–31);
  webhook — HMAC-SHA256 `timestamp.body`, заголовки `X-Lovii-*`, timeout 5с
  (Deliverer :42–59); **sms — заглушка** (warning, шлюз не подключён, :63–70).

## Поводы вне заказного контура

- **ПЭП-код подписи** (SZ-055, 18.09): после pull-выплаты НПД создаётся
  закрывающий документ и уходит пуш «Код: N …» — код подписывает ПЭП-отчёт;
  сбой пуша не роняет выплату (есть resend). См. [04](04-bally-koshelek-platezhi.md).

## Поводы (карта OrderStatusNotificationGroups.php:33–58)

| Событие | Пуш/письмо клиенту | Точке |
|---|---|---|
| created (заказ размещён) | email «принят», пуша нет | пуш «Новый заказ» + боты |
| submitted | **тишина** | напоминание «не принят» (2–60 мин) |
| accepted | «принят» (T-009, 29.09) | боты |
| ready | «готов к выдаче» (самовывоз) / «собран» (доставка) (T-009, 29.09) | боты |
| preparing | «готовится» | смена статуса (боты) |
| handed_to_delivery / on_the_way | «передан курьеру» | боты |
| completed | «доставлен» | боты |
| cancelled / failed | «отменён» | пуш отмены + боты + партнёрские каналы |

**С 21.09 email-канал уведомлений о заказах ЗАКРЫТ решением владельца** —
почта только для отчётов и документов (квитанции, ПЭП). Строки «email» в
таблице выше относятся к срезу до 21.09; новые заказные письма не отправляются.
Клиентские пуши по темам: заказные статусы = тема `order_status` (SZ-069).

## Service worker (PWA)

- vite-plugin-pwa, autoUpdate, precache ≤3 МБ, navigateFallback c denylist `/api/`,
  importScripts push-sw.js; runtime: api — NetworkFirst, kuper-CDN — CacheFirst
  (vite.config.ts:41–105).
- Известная проблема: серия пересборок dist → старый SW отдавал старый index.html,
  SPA тянул новые чанки → 404 → навигация молча отменялась («ссылки кабинетов не
  работают»). Лечение: chunk-recovery (перезагрузка при 404 чанка, guard от циклов —
  router/chunk-recovery.ts), «Очистить кэш и обновить» в настройках (SZ-027),
  тест-режим `VITE_DISABLE_SW=true` (unregister + чистка кэшей — ReloadPrompt.vue:20–29).
  На прод: плашка «Доступна новая версия» + update каждый час.

## Кандидаты в «не хватает» (решает владелец)

1. ~~Пуши клиенту на accepted/ready~~ — **ЗАКРЫТО 29.09** (T-009, merge
   `ed3478b2`; ready-текст по delivery_type, push-only).
2. ~~`push:prune-dead` не в планировщике~~ — **ЗАКРЫТО** (F-073, daily).
3. Клиентский пуш «заказ создан» — решить, нужен ли (email-канал закрыт 21.09,
   так что пуш — единственный мгновенный повод у клиента).
4. SMS-шлюз (заказные уведомления + партнёрский канал) — заглушки.
5. MAX long-poll воркер отсутствует (только вебхук) — убедиться, что вебхук
   стабилен на проде.
6. Клиентские боты о статусах заказа — в конфиге заявлены, в коде нет.

## Сверка владельцем

(пока пусто)
