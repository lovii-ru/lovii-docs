# 09. Кабинет b2b (точки и партнёры) — как есть

> Срез: 2026-09-17, **обновлено 2026-09-19** (инвайт админом, OTP codeLength
> из канала), **2026-10-04** (аудит Super Z: верификация юрлиц — кнопка в
> админке 20.09 + ресурс Partners; авто-самовывоз 30.09), **2026-10-04,
> дельта 03.10** (дубль мерчанта — исправлено ×2; заявка без промокода —
> 422, раздел ниже) и **2026-10-12** (дельта 08–12.10: план «b2b заработает
> как положено» закрыт полностью, APP-1…9, раздел «Заказы → Чеки»,
> самостоятельная верификация — раздел ниже). Рабочая заметка (класс W), не
> канон. Формат — [README](README.md).
> **2026-11-17** (дельта 18.10–17.11: tbank_shop_code, RU-locale/доска,
> маска телефона — раздел ниже).

## Дельта 18.10–17.11 (tbank_shop_code, RU-locale, маска телефона)

- **tbank_shop_code — карточка получателя выплат (04.11, Мультирасчёты
  фаза 2, `066245a` → staging):** миграция
  `2026_11_03_000001_add_tbank_shop_code_to_partner_payout_accounts.php`;
  заполняется волной Б после регистрации точки в acqapi (sm-register,
  mTLS НУЦ — у владельца: Госуслуги CSR 054 + IP-WL). Core-side:
  `PayoutBeneficiaryService::snapshotForPartner` несёт shop_code в снимке
  выплат (session
  `lovii-core/docs/sessions/125-multisplit-phase2-deal-closure.md`).
  На проде — пустая колонка (аддитивный след инцидента 16.11, записей ноль).
- **Русский язык/даты/суммы + доска заказов (10.11, `e4cc2be`, PR#20 —
  staging):** визуальный QA 10.11 (продолжение —
  HANDOFF-2026-11-10-visual-qa-fixes); попутно `789d19f` — название филиала
  через getStateUsing (пустая строка в name обходила formatStateUsing).
- **Маска телефона (10.11, решение владельца; session
  `lovii-b2b/docs/sessions/035-phone-mask-cancelled-failed.md`):**
  `OrderResource::maskPhone` — «+*** *** ** XX» у Cancelled и Failed
  **бессрочно** (раньше полный телефон был открыт у всех не-Completed
  бессрочно); Completed — 7 дней как было; активно исполняющиеся статусы —
  полный телефон. Гейт b2b: unit 588 passed.
- **Чистка staging-БД (10.11, одобрена владельцем):** 103 записи
  `order_submissions` submitted → failed («QA cleanup 2026-11-10»); ветка 1:
  name='' → «Белы Куна, 4к1» (данные + код-фикс `789d19f`); 7 заказов
  total=0 — оставлены (терминальные/безвредные, FK-цепочки).
- **CI-гигиена (15.11, `ce2abc1`, PR#22):** deprecated withSetProviders()
  убран из rector.php.
- **Прод:** кабинет b2b — доконтрольное состояние инцидента 16.11 (последний
  релиз — PHP 8.5.12, PR#19, 24.10); всё выше — staging, ждёт «го».

## Дельта 08–12.10 (план «b2b заработает», APP-1…9, чеки)

- **План «b2b заработает как положено» (08–09.10) — ЗАКРЫТ ПОЛНОСТЬЮ**
  (`workspace/ПЛАН-2026-10-08-b2b-zarabotaet.md`): волны B2+B4+B5 (ed2fa05),
  B3/D1/D2 (c91941d+38e717e+7be849b), dead-letter моста sz037 (f389384;
  PR #12 — в проде), обход b2b по живому сценарию + закрытие регистрации
  (2b9d234, 646c1b1). Три промоушена staging→master (PR #11/#13) — **b2b
  в проде полностью**; прод-обход пройден (юзер 1, 16 разделов).
- **APP-волна (09.10, по вердиктам владельца):** APP-6 «+ Товар /
  + Категория», APP-7 (429 с живым retry_after), A-P01 (аудит арены —
  ограниченное окно Completed на доске: 200 вместо зависания), A-P03
  (инвалидация кэша категорий через internal-мост к core — b2b `0bd4613`,
  11.10). Системная находка: кастомные blade без компиляции Tailwind
  (security-страница переписана, 3 файла в очереди).
- **Верификация стала самостоятельной (APP-9 часть 1, 09.10):** страница
  VerifyPartner дополнена блоком реквизитов верификационного 1 ₽ (код VER-*,
  куда платить, назначение; session 033, staging `95996c2`) + копирование
  каждого поля и назначения в один клик (4fb7524, 955cc18 с fallback
  execCommand); инвойс-заглушка 404 удалена (путь оплаты живёт в app/core).
  env b2b (staging+prod) вписаны. Заявитель платит без участия владельца;
  прод-заявка №2 (VER-2-LOKU4G1VOB) апрувнута, ждёт входящий платёж.
- **Раздел «Заказы → Чеки» (T-038, 08.10, `a1ee8f5`):** реестр фискальных
  чеков по заказам точек партнёра (`FiscalReceiptResource`, тенанси),
  база месячного отчёта §6.4.2 канона. Гейт 576/576.
- **Доска заказов (A-P01):** окно Completed ограничено — доска отдаёт 200
  (было зависание на больших выборках); приватность телефона — без
  изменений (7 дней после completed, далее маска).
- **Хвосты:** уникальный индекс карточек выплат — возможный хвост в этом
  репо (граница волны 2 гейта выплат); model policies на финресурсы —
  отдельная задача (b2b-часть); «тест канала» — ждёт core-таблицу
  deliveries.

## Дельта 03.10 (дубль мерчанта и «представитель обязателен»)

- **Дубль мерчанта при повторной заявке — исправлено двумя фиксами:**
  `attachBrandToVerifiedPartner` (путь верифицированного ИНН) создавал Merchant
  безусловно → переиспользование бренда при совпадении ИНН + нормализованного
  имени (core `fc19ee34`); промокодный путь игнорировал фиксы SZ-082
  (`findExistingBrand` применён во всех трёх местах создания, core `090bf958`).
  Данные staging вылечены (302 soft-delete). Гейт 1683 🟢.
- **Заявка МСП без резолвящегося промокода → 422 `representative_required`**
  (решение владельца 03.10: нет промокода — нет представителя, некому апрувить);
  все новые заявки сразу `awaiting_rep_approval`; путь SZ-007 (submitted)
  удалён как мёртвый; app — гарда `/business` не пускает в сценарий без
  `inviter_code`. Для приглашения точек это значит: invite-цепочка
  «представитель → промокод → заявка МСП» — единственный путь.

## Что это

Filament-панель для партнёров (юрлиц) и их сотрудников: заказы (канбан),
каталог (позиции/категории), филиалы (часы, доставка, зоны), команда,
уведомления, аудит. Схема БД `lovii_b2b`; commerce-таблицы — core, пишутся
напрямую через соединение `pgsql_core`.

## Панель и структура

- Панель `partner` (путь /panel), tenancy по `Partner` (slug) —
  PartnerPanelProvider.php:40–70; пункт «Добавить компанию»; автодискавери ресурсов.
- Ресурсы (app/Filament/Resources/): Orders (OrderResource, OrderSubmissionResource),
  Catalog (PositionResource=MerchantOffer, CategoryResource), Merchants
  (MerchantResource=магазин, BranchResource=филиалы + зоны), Team
  (PartnerUserResource, InvitationResource), System (PartnerNotificationChannelResource,
  PartnerAuditLogResource, ImportJobErrorResource).
- Страницы: Dashboard (6 виджетов: верификация, статистика заказов, выручка,
  здоровье каталога, последние заказы, активность), OrderBoard (канбан),
  VerifyPartner, AddCompany, IntegrationHealth (read-only + resync).

## Данные и связь с core

- Схема `lovii_b2b` (миграция 000000); все B2b-модели на соединении `pgsql_b2b`,
  core-модели — `pgsql_core` (CoreModel.php:12). Дефолтное соединение b2b — своя схема.
- Таблицы: partners, partner_users (+partner_sessions), partner_invitations,
  partner_memberships (many-to-many юзер↔партнёр, роль, branch_ids jsonb, status),
  partner_audit_logs, partner_notification_channels, partner_ui_preferences;
  у партнёра: inn, dadata_party, **verified_at**, representative_approved_at.
- `partner_applications` живёт в **core** (public), с условным FK на
  lovii_b2b.partners; материализация черновика юрлица — оттуда.
- Cross-schema FK: `merchants.partner_id`, `merchant_branches.partner_id` →
  lovii_b2b.partners.

## Авторизация и роли

- Пользователь кабинета — `PartnerUser` со связью `core_user_id` (unique);
  **пароля нет** — вход по OTP через core API (requestCode/sendCode/confirm →
  `authenticateByOtp(coreUserId)` — CoreApiClient.php:26–55, PartnerAuthService.php:19–33).
- Доступ: статус active + активный membership; tenants = партнёры по memberships;
  лимит ≤5 неверифицированных юрлиц на юзера.
- Роли (PartnerRole.php:7–68): **owner** (всё, вкл. team.update_role/revoke,
  partner.verify, audit.view), **manager** (без смены/отзыва команды и верификации),
  **operator** (просмотры + toggle наличия + переходы/отмена заказов),
  **catalog_editor** (каталог без заказов). Проверка — `PartnerUser::grants()` по
  текущему membership. Shield/Spatie **не используются** — 13 явных политик.
- Приглашать в команду может и **администратор** (team.invite; решение владельца
  2026-09-17, b2b `d276ea6` + матрица прав тестами `7860809`).
- OTP-код входа: длина берётся из канала доставки (b2b `51e1b82`, синхронно с core).

## Позиции (товары)

- PositionResource: цена в рублях (хранение копейки), дерево категорий, до 10 фото
  (серверный ресайз Imagick: кап 2048px, цель ≤500 КБ, лестница качества 85/75/65 —
  ImageNormalizer.php:32–66), bulk вкл/выкл наличия, клон, inline-правка цены.
- Медиа хранятся на `catalog_products.media` (не на оффере); Product+Offer пишутся
  в одной транзакции pgsql_core.
- Привязка к филиалу (SZ-013): branch_id Select или «все филиалы» (NULL);
  при единственном активном филиале — авто-привязка.
- Реиндекс поиска: отдельного хука нет — Scout-трейт MerchantOffer сам индексирует
  при сохранении модели ( shouldBeSearchable = is_active && is_available).

## Заказы

- Канбан (8 колонок, drag-drop с проверками, поллинг 15 с) + таблица с фильтрами +
  деталка (timeline по историям статусов). Создание/редактирование запрещено
  политикой — заказы только из клиентского app.
- Скоупинг: юрлицо через merchant + whitelist филиалов оператора
  (partner_memberships.branch_ids, NULL = все).
- Действия: легальные переходы и отмена с причиной; запись в pgsql_core +
  аудит + мост в core (подробно в [03](03-zakazy.md)).
- Приватность телефона покупателя: полный номер 7 дней после completed, далее
  маска (OrderResource.php:297–323).

## Настройки точки (BranchResource)

- Часы работы (WorkingHoursField + серверный валидатор/нормализатор), тумблеры
  доставки/самовывоза, min/max_delivery_minutes, min_order_amount (ввод в рублях,
  хранение копейки), адрес с Яндекс-пикером, статус филиала, клон филиала.
  **Дельта 30.09: авто-включение самовывоза точке без доставки** (инвариант в
  MerchantBranch, синхронизирован в b2b и admin; стенд 94→0 «мёртвых» точек).
- Зоны доставки — полноценный UI (см. [08](08-dostavka-adresa-geo.md)).
- Платформенный тариф точки (start/basic/pro) в b2b **не управляется**.

## Партнёры (юрлица) и верификация

- **PartnerResource не существует** — юрлица не редактируются из панели.
- Верификация: страница VerifyPartner для самого партнёра (read-only сводка
  DaData + ссылка на счёт; ability partner.verify), баннер-виджет до верификации.
- **Установка `verified_at` — ~~только ручной UPDATE извне~~ — с 20.09 три пути**
  (VER-платёж, автопрогон рубля, **кнопка в lovii-admin**); ~~план предполагал
  админку lovii-admin — там ресурса на партнёров тоже нет~~ — **устарело 04.10**:
  в lovii-admin есть ресурс `Partners` (ListPartners/ViewPartner) с кнопкой
  «Верифицировать» (`ViewPartner::verifyAction`, право `Verify:Partner`, вызов
  core internal API, повтор закрыт 409) — подтверждено по коду staging 04.10.
  Ручной UPDATE остаётся осознанным обходом (правило фиксации в session-доке).
  Арт. `b2b:partner:approve-representative` ставит только representative_approved_at.
- Счёт (invoice) — стаб 404 («real PDF is not implemented yet», routes/web.php:39–42).

## Аудит и фоновые процессы

- `partner_audit_logs` через AuditRecorder: merchant/branch/zone/category/product/
  offer/modifier/team/channel события + специализации (working_hours, availability,
  suspend/reactivate/role_updated); заказы — только явный order.status_transitioned.
- Планировщик: prune аудита (365 дней), prune приглашений (daily), чистка сессий
  (hourly). Очередь: Redis, отдельный docker-сервис `queue` (мост SZ-037).

## Чего нет (факты)

- Управление юрлицами (PartnerResource) и платёжные экраны — отсутствуют.
- Отправка писем из b2b — нет (b2b только управляет каналами, шлёт core).
- 2FA/SecuritySettings, «тест канала» (ждёт core-таблицу deliveries),
  восстановление пароля (паролей нет), Horizon, Sentry, /metrics — в tech-debt.
- Филиалы-«сети» без кабинета (авто-импорт) — контур отдельный (SZ-005).

## Кандидаты в «не хватает» (решает владелец)

1. ~~Верификация юрлиц: единственный путь сегодня — ручной UPDATE в БД~~ —
   **закрыто 20.09**: три пути (VER-платёж/автопрогон/кнопка админки) + ресурс
   `Partners` в lovii-admin (04.10 подтверждён по коду). Остаток: редактирование
   юрлиц из панелей — нет.
2. Тариф точки (start/basic/pro) нигде не переключается — поле есть, UI нет.
3. PDF счёта на заявку — стаб 404 (путь верификации платёжом живёт в app/core,
   но документ-счёт не существует).
4. Вход в b2b завязан на OTP core — при недоступности core кабинет недоступен
   (осознанно; зафиксировать).

## Сверка владельцем

(пока пусто)
