# 03. Заказы: жизненный цикл — как есть

> Срез: 2026-09-17, **обновлено 2026-09-19** (гейт подписки включён, минимум
> заказа энфорсится — см. отметки по тексту), **2026-10-12** (дельта 08–12.10:
> фискальный блок в квитанции, APP-8 «Оформлен», A-P08/A-P02) и
> **2026-11-17** (дельта 18.10–17.11: В-8 — состав оплат чека type 4,
> «Продолжить путь», откат two-pane, маска телефона b2b — раздел ниже),
> **2026-11-24** (дельта 18.11–24.11: `bonus_spent`/бейджи списка, тихий
> OrderView при `payment_not_required` — раздел ниже). Рабочая заметка (класс W),
> не канон. Формат — [README](README.md).

## Дельта 18.11–24.11 (bonus_spent, бейджи, zero-total)

- **Бейджи и баллы списка заказов (21.11, core `31b4be3` — APP-P015 F-1/F-2
  stage 1, session `lovii-core/docs/sessions/129…`; в проде с 23.11):**
  `OrderListResource::bonus_spent`; `OrderBadges::for` — на отменённом
  «Оплачено» нейтральный Secondary, платёжный бейдж только при
  подтверждённом платеже. app: бейдж «Оплачено баллами» в карточке заказа,
  статусы карточек «Истории» — вариант В1 «Тихая строка» (21.11, `f66be70`,
  решение владельца).
- **Тихий OrderView при zero-total (23.11, app `3ea9828`):** при
  `payment_not_required` (заказ целиком баллами) экран заказа без платёжных
  состояний; `canPay = total>0` (баг №144 — см. [04](04-bally-koshelek-platezhi.md)).

## Дельта 18.10–17.11 (В-8, «Продолжить путь», откат two-pane)

- **В-8 (19.10) — состав оплат чека ИЗМЕНЁН (модель 17.10 отменена):** чек на
  полную стоимость; оплата = type 1 (деньги) + type 4 (списанные баллы, тег
  1217); 100% баллами → одна строка type 4; начисление кэшбэка в чеке не
  отражается. core `b5208698` → staging (гейт 1809 🟢; живая проба заказа 34:
  83150+30000=113150 — session `lovii-core/docs/sessions/123-v8-points-type4.md`).
  Матрица 18.10 (session 121): 9 сценариев оплат на staging, все confirmed
  (ФД 50008–50024); карта/СБП не различаются, два чека на заказ (предоплата
  на confirmed платежа, полный расчёт на ready). P0 «чек-без-баллов» закрыт
  05.11 (фикс `c3140593`, staging; аудит — hub `cfbed7f9`). Аномалии на
  владельца (открытые, session 121): А-1 — скидка при 100% баллах 2632 ₽
  вместо 5000 ₽ (заказ 31, интеракция бонусы×промо); А-2 — непоследовательная
  платёжная нога 100%-балльных заказов (28 — zero-payment points; 31 —
  платежа нет → нет prepayment-чека).
- **«Продолжить путь» (17.11, app PR#123 + уточнение PR#124; session
  `lovii-app/docs/sessions/179-home-continue-path.md`):** блок на Главной для
  авторизованного покупателя (`HomeContinuePath.vue` + `package/continue-path.ts`):
  активный заказ (первый, чей статусный бейдж не терминальный) →
  `/profile/orders/:id`, иначе корзина с позициями (счёт = Σ quantity, сумма =
  Σ subtotal) → `/cart`; ничего — блок не рендерится. Загрузка лениво (1500
  мс после маунта), ошибки гасятся. ⚠️ `GET /orders` (OrderListResource) не
  отдаёт `status` — активность определяется по тексту статусного бейджа
  (`ACTIVE_ORDER_BADGE_TEXTS`: терминальные — «Доставлен», «Выдан клиенту»,
  «Отменён», «Ошибка»; при смене подписей в core — синхронизировать).
- **Экран «Истории заказов»: two-pane → откат (07.11 → 17.11):** TwoPaneLayout
  (фолд ≥680, master-detail) введён PR#100 (07.11, session 175); **17.11
  откат на прод-эталон single-pane** (PR#122, squash `3099a1f`; session 178 —
  владелец на 1024 назвал страницу сломанной; named views `list`/`default`
  убраны, контейнер несут сами модули, капсула 760; TwoPaneLayout в ДС
  остаётся).
- **Кабинет b2b (staging, НЕ промоушенено):** русский язык/даты/суммы + доска
  заказов (`e4cc2be`, 10.11); маска телефона «+*** *** ** XX» у Cancelled и
  Failed — бессрочно, у Completed — 7 дней как было, активные статусы —
  полный телефон (OrderResource::maskPhone; session
  `lovii-b2b/docs/sessions/035-phone-mask-cancelled-failed.md`).
- **PaymentResultView (05.11, E2 P3-4, session 174):** pending разделён по
  факту `order.payment != null`: записи нет — «Ожидаем оплату / Заказ
  сохранён. Как только оплата начнётся — экран обновится сам» (ручной URL,
  устаревшая ссылка, гонка инициализации формы); запись есть — прежний текст
  «Форма оплаты открыта…». Опрос статуса не менялся.
- **Чистка staging-БД (10.11, одобрено владельцем):** 103 записи
  `order_submissions` status=submitted → failed («QA cleanup 2026-11-10»);
  7 заказов total=0 оставлены (терминальные/безвредные — FK-цепочки).

## Дельта 08–12.10 (чеки в жизненном цикле, «Оформлен»)

- **Фискальный блок в квитанции (T-038, 08.10):** `GET /orders/{id}` отдаёт
  блок `fiscal` (вид/статус/ФД/ФП/ofd_receipt_url) — ссылки на чек видны
  только после confirmed; в app-квитанции блок «Фискальный чек» с кнопками
  «Открыть чек» / «Поделиться». Триггеры: чек №1 «Предоплата 100%» на
  payment confirmed; чек №2 «Полный расчёт» на передаче заказа
  (`FISCALIZATION_FULL_PAYMENT_ON`, дефолт ready — развилка владельца);
  чек возврата на refund/чарджбэк/отмену. Контур выключен по умолчанию —
  детали [12](12-finkontur-v-kode.md).
- **A-P08 (арена, 11.10):** фискальная джоба диспатчится ЗА транзакцией
  (RefreshDatabase-грабля) + свип `fiscal:retry-pending` для зависших.
- **4×P1 платежей (арена, срез 2):** лок идемпотентности, гард
  SubmitOrderJob (дубль джобы не создаёт второй заказ), Confirm только для
  submitted + проверка результата банка, пустой GetState → 503.
- **APP-8 (09.10):** начальный статус заявки МСП для пользователя —
  «Оформлен» (status_label списков/детали); служебный «Отправлен» скрыт
  из таймлайна истории МСП (дублировал). Лестница статусов самой заявки
  не менялась.

## Что это

Заказ рождается в app покупателя, статус ведут точка (b2b-канбан или кабинет МСП
в app) и система (автоподача, платежи). Все смены статусов — через одну статусную
машину core с историей; b2b пишет в общую БД и переизлучает событие в core через
internal-мост (SZ-037).

## Лестница статусов

Enum `OrderStatus` (app/Domain/Order/Enums/OrderStatus.php:12–21):
`created → submitted → accepted → preparing → ready → handed_to_delivery →
on_the_way → completed`; боковые: `cancelled`, `failed` (терминальные).

Разрешённые переходы (OrderStatus.php:26–39):

| Из | Куда |
|---|---|
| created | submitted, cancelled, failed |
| submitted | accepted, cancelled, failed |
| accepted | preparing, cancelled |
| preparing | ready, cancelled |
| ready | handed_to_delivery, completed, cancelled |
| handed_to_delivery | on_the_way, completed |
| on_the_way | completed |

Две цепочки финала (DeliveryType, MspOrderActions.php:17–29): самовывоз —
`…→ ready → completed` («Выдан клиенту»); доставка —
`…→ ready → handed_to_delivery → on_the_way → completed` («Доставлен»).

Единственная точка смены в core — `OrderStatusMachine::transition()`
(OrderStatusMachine.php:28–73): атомарно — update заказа, запись в
`order_status_histories`, **возврат списанных баллов при cancelled/failed** (:66–68);
после коммита — событие `OrderStatusChanged`. Причина отмены обязательна.

## Кто переводит статус

| Кто | Как | Source |
|---|---|---|
| Система | `SubmitOrderJob`: created→submitted через секунды после чекаута (SubmitOrderJob.php:34–70) | system |
| Платёж | вебхук Т-Банка confirmed: created→submitted (HandleTBankNotificationAction.php:157–162) | payment |
| Точка в app (МСП) | `PATCH /msp/orders/{order}/status` (routes/api.php:275); точке недоступен failed | msp_app |
| Точка в b2b | канбан drag-drop + экшены деталки (см. ниже) | partner_cabinet |
| Клиент | только отмена: `POST /orders/{order}/cancel`, **только** в created/submitted, причина 3–500 симв., иначе 422 `cancel_not_allowed` (CancelOrderController.php:29–50) | client_app |

## Кабинет b2b (точка) и мост b2b→core

- Канбан `OrderBoard` (Filament-страница): 8 нестультильных колонок, drag-drop →
  `moveOrder()` с проверкой tenant-скоупа, policy и `canTransitionTo()`
  (OrderBoard.php:26–136); автоперерисовка `wire:poll.15s`. Создать/отредактировать
  заказ в b2b нельзя — заказы только из клиентского приложения (OrderPolicy.php:31–44).
- Скоупинг видимости: мерчант партнёра + whitelist филиалов оператора
  (`partner_users.branch_ids`) — OrderResource:73–87.
- `applyTransition()` пишет статус и историю **напрямую в общую БД core**
  (соединение `pgsql_core`) + audit-запись (OrderResource.php:360–402).
- **Мост (SZ-037)**: после коммита — queued-job `NotifyCoreOfOrderStatusTransition`
  (tries=10, backoff до 30 мин) → `POST {CORE_API_URL}/api/internal/v1/orders/{id}/status-events`
  с `X-Internal-Secret` (CoreApiClient.php:33–52). Core переизлучает
  `OrderStatusChanged`; идемпотентность — по `history_id` (Cache::add, 30 дней);
  409 при расхождении статуса (EmitOrderStatusEventController.php:30–64).
  Недоступность core не ломает переход в b2b.

## Уведомления (все из core, событие `OrderStatusChanged`)

- Карта поводов (OrderStatusNotificationGroups): preparing → «готовится»,
  handed_to_delivery/on_the_way → «передан курьеру», completed → «доставлен»,
  cancelled/failed → «отменён». **Актуализация 29.09 (T-009, merge ed3478b2):**
  accepted → «принят», ready → текст по delivery_type (самовывоз «готов к
  выдаче — можно забирать», доставка «собран — скоро передадим курьеру»);
  тишина осталась только на created/submitted.
- Клиенту: WebPush (VAPID; без ключей канал молчит) — push-only: email-нога
  статусов глушится флагом `push.email_order_status=false` (решение владельца
  21.09; dedupe-ключ `order_status:{id}:{group}` сохранён в коде).
- Точке: пуш о новом заказе и отмене, боты MAX и Telegram (Listeners/NotifyMerchant*),
  **напоминания о непринятых заказах**: `orders:remind-new` каждую минуту, пуш
  «Заказ #N ещё не принят» через 2 мин после создания и до 60 мин
  (routes/console.php:11–13, config/push.php:47–50).
- Партнёру: роутер по каналам `partner_notification_channels` — email / webhook
  (HMAC) / sms (PartnerNotificationRouter.php:14–32; sms — заглушка).

## Экраны покупателя (app)

- История: `/profile/orders` → OrdersModule, карточка с бейджами из `order.badges`
  (OrderPreview.vue:64–68); API `GET /orders` (offset-пагинация).
- Деталка: `orders/:id` → ProfileOrder.vue — состав, суммы (subtotal/delivery/total),
  причина отмены, **квитанция** (SZ-017: «не является фискальным документом… чек
  будет доступен после оплаты» — OrderReceipt.vue:77–80), отмена, оплата
  (повторная при не-authorize/не-confirm).
- Кабинет МСП в app: `/cabinet/msp/orders` + деталка — пикер переходов строится из
  `allowed_transitions` ответа core, отмена с причиной (MspOrderDetail.vue:85–211).

## Отмена, возврат, начисления

- Возврат **списанных баллов** — в транзакции статус-машины при cancelled/failed
  (идемпотентно, тип adjustment) + страховка-листенер для b2b-пути
  (ReturnSpentPointsOnOrderCancellation.php:11–31).
- Возврат **денег** — отдельный контур (канон: FINANCIAL_CONTOUR §5): вебхук
  Refunded/Reversed/Chargeback → возврат кэшбэка + зеркальный разворот пула
  (HandleTBankNotificationAction.php:173–197); чарджбэк подтверждает оператор из
  lovii-admin (`POST /api/internal/v1/orders/{id}/chargeback`, routes/internal.php:22–24).
- Начисления — оба по **confirmed** вебхука Т-Банка (тело не доверяется, статус
  перепроверяется GetState):
  - кэшбэк клиенту: `earnFromOrder`, процент — из `loyalty_rules.earn_percent`
    (канон: PARAMS.md), идемпотентность unique(wallet, order, type) —
    LoyaltyService.php:29–81;
  - пул платформы: точке 90%, платформе 10% минус комиссия банка; остаток
    делится Компания 40 / Представитель 40 / Амбассадор 20 (config/payments.php:65–99);
    реп — по заявке с апрувом, амб — по префиксу промокода; без промокода —
    фолбэк владельца (правило «МСП без промокода не бывает»);
    **гейт подписки представителя включён на staging** (EC-11, core 6309392,
    флаг `payments.split.rep_subscription_gate=true`): реп без активной подписки
    (актив/grace) теряет 40% пула в пользу Компании, амбассадор не задет
    (DistributeOrderPoolAction.php:250–263).
  - **Дельта 02.10 (инцидент №442, core `1be693fe`, деплой ✅):** точка без
    `partner_id` молча пропускала ногу order_income («доля точки» застревала
    на номинале). Фикс: фолбэк branch→merchant partner в
    DistributeOrderPoolAction/PostChargebackBankFeeAction; `partner_id`
    заполняется при создании точки (MSP + заявка); команды
    `branches:audit-partners` (инварианты) и `billing:backfill-point-legs`
    (коррекция ног, `--apply`). На staging применено (17 точек, заказ №442
    допроведён); 9 точек старых сидов без партнёра — мусор тестовых данных
    (оплат не имеют).

## Чего нет / ограничения (факты)

- Курьерский интерфейс (фаза D) не реализован: курьерские шаги ставит сама точка;
  `courier_app` не встречается; трекинга курьера нет (MspOrderActions.php:25–29).
- Чаевые — не найдено (grep core/app/b2b — 0).
- Фискальный чек — не найден (ККТ из агентской схемы не подключена); квитанция
  явно «не фискальный документ».
- Внешние интеграции заказов: enum `order_channel` и `OrderExternalState`/
  `OrderSubmission` есть, но `SubmitOrderJob` пишет provider/external_id = null —
  реальной отправки во внешние системы (POS/CRM) нет (SubmitOrderJob.php:42–53).
- `orders.method` (канал эквайринга) в БД нет — пул считается как «карта» по
  умолчанию (DistributeOrderPoolAction.php:220–229).
- ~~accepted/ready — без уведомлений клиенту~~ — **устарело (правка 04.10)**:
  пуши на accepted/ready реализованы 29.09 (T-009, merge `ed3478b2`; см. [07](07-pushi-uvedomleniya.md)).

## Кандидаты в «не хватает» (решает владелец)

1. Пуши на accepted («заказ принят») и ready («можно забирать / курьер забрал») —
   сейчас самые ожидаемые клиентом статусы молчат. → карточка
   `archive/tasks/T-009-client-order-status-pushes.md` (закрыта 29.09 — пуши реализованы).
2. Таймаут: точку о непринятом заказе система напоминает 2–60 мин, но дальше —
   ничего: заказ висит submitted бессрочно, клиент ждёт без эскалации.
3. Автопереход готового заказа: ready → completed по истечении N дней (сейчас
   completed ставит только точка).
4. Чек/фискализация — зафиксировать как вне MVP или поставить в очередь.
5. Отмена клиентом после accepted — сейчас нельзя (только created/submitted);
   решить, ок ли это для поддержки.

## Сверка владельцем

(пока пусто)
