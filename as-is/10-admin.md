# 10. Админка lovii-admin — как есть

> Срез: 2026-09-17, **обновлено 2026-09-29** (T-023 Фаза D: группа «Финансы» —
> «Операции ledger» с фильтрами и разворотом транзакции по дереву; T-024:
> полировка дерева чарджбэков) и 2026-09-19 (первая редактируемая страница:
> платформенный минимум заказа). **2026-10-04** (аудит Super Z: ресурс
> Partners с кнопкой верификации — подтверждён по коду; русские подписи
> проводок 29.09). **2026-10-12** (дельта 08–12.10: реестр «Финансы →
> Фискальные чеки» + кнопка «Повторить», B05 page-shield — раздел ниже).
> Рабочая заметка (класс W), не канон.
> Формат — [README](README.md).
> **2026-11-17** (дельта 18.10–17.11: RBAC demo-safety — раздел ниже).

## Дельта 18.10–17.11 (RBAC demo-safety, гард админов)

- **RBAC действий профиля/заказа + гард удаления админов (15.11,
  преддемо-фикс-волна E, PR#7 `c45a2c4` — staging; session
  `lovii-admin/docs/sessions/035-demo-safety-rbac.md`):** E-A1/E-A2 —
  blockUser/unblockUser/loyaltyAdjustment (ViewUser) и
  retrySubmission/cancelOrder (OrderActions) были доступны любой роли с
  View:* (без authorize/проверки); теперь видимость по can + authorize() +
  abort_unless(403) в теле действия; loyaltyAdjustment —
  requiresConfirmation + явный текст диалога (ru/en); blockUser/unblockUser —
  тексты modalDescription. Новые пермиссии **Block:User /
  WalletAdjustment:User / Retry:Order / Cancel:Order** — миграция
  `2026_11_15_090000_create_demo_safety_action_permissions.php`
  (insertOrIgnore, идемпотентно; выдача по эталону волны B — только
  super_admin явно, остальным ролям выдаёт владелец через Shield → Роли).
  E-A3: DeleteBulkAction в реестре админов — гард удаления **себя** и
  **последнего активного super_admin** (в т.ч. массовое выделение всех
  супер-админов разом) — Notification+Halt. Тесты DemoSafetyRbacTest — 12
  сценариев (локально не гонялись — CI PR). Радиус: ViewUser.php,
  OrderActions.php, UsersTable.php, миграция прав, lang/ru+en, тест;
  политики ресурсов не менялись (поддержка/операции видят реестры без
  кнопок до выдачи прав).
- **Прод:** админка — доконтрольное состояние инцидента 16.11 (последний
  релиз — PHP 8.5.12, PR#5+PR#6, 24.10); RBAC — staging. В проде с 13.10
  остаются: UI «Манифесты выплат», 5 Shield-политик финресурсов
  deny-by-default, реестр «Финансы → Фискальные чеки» + «Повторить».

## Дельта 08–12.10 (фискальные чеки, B05)

- **Реестр «Финансы → Фискальные чеки» (T-038, 08.10, `3b1a33f`):**
  read-only реестр `FiscalDocuments` — вид/статус/ФД/ФП/касса/ошибки/ретраи
  + фильтры; в проде с релиза 08.10. **Row-action «Повторить»** (08.10,
  `d88bd99`): только failed, мост CoreApiClient → internal
  `POST /api/internal/v1/fiscal-documents/{id}/retry`, тосты об ошибках
  ядра; retry_count инкремент починен на стороне core (`559839c`).
- **B05 (арена этап B, 11.10, admin `4b23411` — в релизе 12.10):**
  HasPageShield на страницах PaymentChannel / BankTransitAccount
  (default-deny, super_admin через Gate::before) — раньше секрет терминала
  был виден в iframe-URL без page-shield. Model policies на финансовые
  ресурсы — отдельная задача (бэклог).
- Гейт 557/557; прод — релизы 08.10 (edd0ac8) и 12.10 (50ac95e8).

## Финансы: «Операции ledger» (29.09, merge `3046aad`)

- Новая группа навигации «Финансы» → «Операции ledger»: все проводки рублёвого
  ledger (read-only, pgsql_core). Колонки: транзакция (source#id), тип, узел,
  казна, ±сумма, комментарий. Фильтры: источник транзакции, тип проводки,
  казна, пользователь (телефон), узел (тип+id), период.
- Страница проводки — **разворот транзакции по дереву** (T-023 Фаза C):
  сводка узлов (пришло/ушло/итог, Σ) + все проводки; бейджи «Σ = 0» /
  «расхождение»; для чарджбэков — синтетический узел `external:bank`
  с пометкой «Внешний отток» (решение владельца 29.09).
- Дерево считает `FinancialTreeService` — read-only зеркало Фазы C ядра;
  при изменении подписей узлов в core менять СИНХРОННО (правило в докблоке).

## Партнёры (юрлица) — верификация из админки (Б-3, 20.09 + расширение)

- Ресурс `Partners` (`app/Filament/Resources/Partners/`: PartnerResource,
  ListPartners, ViewPartner) — подтверждён по коду staging (аудит 04.10).
- Кнопка «Верифицировать» на странице партнёра (`ViewPartner::verifyAction`):
  право `Verify:Partner` (super_admin через Gate::before), requiresConfirmation,
  вызов `POST /api/internal/v1/partners/{id}/verify` через CoreApiClient — все
  проводки (гейт I-5, доводка заявки, audit-строка) создаёт ядро; повтор
  закрыт 409.
- Русские подписи типов проводок в «Операциях ledger» — деплой 29.09
  (session-волна admin; гейт 557/0 30.09).

## Что это

Filament-панель супер-админа (`/admin`): просмотр заказов/пользователей/мерчантов,
чарджбэки, лояльность, интеграции, города, админ-пользователи (Shield).
Commerce-данные читаются из core через `pgsql_core`; **админка core-таблицы не
создаёт и не мигрирует** (правило репо, AGENTS.md:29–32).

## Состав панели

| Группа | Ресурсы | Режим |
|---|---|---|
| Заказы | OrderResource (+items/history/submissions/external states), ChargebackResource | просмотр; экшены retrySubmission, cancelOrder, процессинг чарджбэка |
| Пользователи | UserResource (+addresses/devices/orders/wallet), WalletTransactionResource, AuthOtpSessionResource, GuestSessionResource | просмотр; на юзере: блок/разблок, ручная корректировка баллов |
| Мерчанты | MerchantResource (+branches/offers/integrations), MerchantBranchResource, MerchantCategoryResource, MerchantOfferResource (+модификаторы) | просмотр + экшены статусов: activate/suspend/deactivate/featured/модерация |
| Каталог | CatalogCategoryResource, CatalogProductResource, ProductRequirementResource | CRUD каталога; requirement — список |
| Лояльность | LoyaltyRuleResource | CRUD правил (earn_percent, max_spend_percent) |
| Интеграции | IntegrationResource, ImportJobResource (+ошибки) | мониторинг + retry импортов |
| Система | AdminUserResource (ManageUsers), Roles (Shield), Activity (filament-logger), CityResource | админы/роли/аудит/города |

Дашборд: 6 виджетов (статистика заказов, разбивка по статусам, failures
submissions, мерчанты, здоровье интеграций, пользователи), поллинг 300 с.

## Страница «Платформенный минимум заказа» (единственная редактируемая)

- «Система → Платформенный минимум заказа» (`App\Filament\Pages\PlatformOrderSettings`,
  админка 6611e9e, этап 2 №1 BACKLOG_REVIEW): правит дефолт (600 ₽) и пол (500 ₽)
  строкой core `platform_order_settings` через модель-зеркало и соединение
  `pgsql_core`; своей таблицы/миграции у админки нет.
- Валидация: целые рубли, > 0, ≤ 100 000 ₽, **пол ≤ дефолта**. Правило чтения
  повторяет core `MinOrderPolicy`, без кэша — правка видна сразу.
- Право `View:PlatformOrderSettings` ролям по умолчанию не выдано — super_admin
  (через gate); сохранение пишет `activity('admin')`.

## RBAC (Shield)

- Роли сидом: `super_admin`, `support`, `operations`, `moderator`
  (RolesSeeder.php:13–27). super_admin — gate-bypass (`define_via_gate`,
  intercept before — config/filament-shield.php:74–78).
- Права `PascalCase:Model` (ViewAny:Order…), сидируются миграциями по 12 действий
  на модель; раздача ролям — assign-миграции (support: read заказы/юзеры/кошелёк;
  operations: мерчанты/интеграции; moderator: каталог).
- Политики пишутся вручную (`shield:generate` запрещён — AGENTS.md:120–121);
  create/update/delete на заказах/юзерах — жёстко false.
- Auth: AdminUser (схема lovii_admin), guard web (сессии), `canAccessPanel: true`
  для любого аутентифицированного.

## Схема lovii_admin

`admin_users` (+locale), sessions, password_reset_tokens, spatie-таблицы
(permissions/roles/model_has_*), activity_log, кэш/джобы. Схемы lovii_admin и
lovii_b2b создаёт первая миграция admin. Ядро admin-домена (AdminModel/AdminUser) —
единственные собственные модели.

## Чарджбэк-контур (главная операционная функция)

- Список: подтверждённые платежи (status=confirmed) + фильтр «обработан/не
  обработан» по наличию записи в core `chargeback_logs`.
- Страница ProcessChargeback: показывает ноги начислений (order_income,
  pool_share, payment_income) и предпросмотр зеркала (обратный знак, тип
  chargeback_reversal); оператор вводит комиссию банка в рублях → копейки;
  вызов `POST {CORE_API_URL}/api/internal/v1/orders/{id}/chargeback` с
  `X-Internal-Secret` (CoreApiClient.php:26–41); 409 «уже обработан» не блокирует.
- Core-сторона: атомарно зеркало всех ног + bank fee на счёт Точки + возврат
  баллов (ProcessChargebackController). Прав в Shield на чарджбэки отдельных нет —
  фактически только super_admin.

## Работа с core

- ~35 моделей-копий ядра на `pgsql_core` (синк скриптом core
  `scripts/sync-shared-models.sh`); read-only по умолчанию.
- Белый список записи в core: экшены статусов мерчантов, retrySubmission/cancelOrder,
  корректировка баланса (lockForUpdate + WalletTransaction, DatabaseWalletService.php:16–34).
- Scout/Meilisearch в админке подключён (поиск по каталогу).

## Инфра

- docker: app (:8001), scheduler; сети `caddy` + `lovii-core` (external);
  Postgres/Redis/Meilisearch — из стека core. Healthz/readyz есть.
- `INTERNAL_ADMIN_SECRET` в .env.example отсутствует (только в config/services.php) —
  при деплое задаётся вручную, должен совпадать с core.
- Деплой: staging автопуш, prod — ручной workflow_dispatch с master.

## Чего нет (факты; актуализация 04.10)

- ~~Партнёры b2b: модели есть, **ресурса нет** — верификацию юрлиц из админки
  не сделать~~ — **устарело 04.10**: ресурс `Partners` есть, верификация —
  кнопкой (см. раздел выше); редактирования юрлиц по-прежнему нет.
- Платежи как полноценный ресурс (список всех платежей, refunds) — нет; Payment
  используется только чарджбэками.
- Контент/CMS, настройки платформы, фичефлаги, рассылки — нет.
- Финансовые отчёты сверх 6 виджетов — нет.
- Password reset UI — таблица есть, формы нет.

## Кандидаты в «не хватает» (решает владелец)

1. ~~Ресурс партнёров с кнопкой «верифицировать»~~ — **сделано** (Б-3: 20.09
   + ресурс `Partners`, подтверждён 04.10).
2. Список платежей (все Payment со статусами) — сейчас платежи видно только
   сквозь заказы/чарджбэки.
3. Проверить наличие `INTERNAL_ADMIN_SECRET` в env стенда (в .env.example забыт).
4. Минимальный финансовый отчёт (выручка/пул/комиссии за период) — данные в
   ledger_entries уже полные.

## Сверка владельцем

(пока пусто)
