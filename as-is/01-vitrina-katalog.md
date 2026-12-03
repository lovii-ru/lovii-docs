# 01. Витрина и каталог — как есть

> Срез: 2026-09-17, **обновлено 2026-09-29** (SZ-083: ядро убрало фильтр типов
> — `types[]` игнорируется; новые фильтры каталога: каналы получения, «за час»,
> sort=newest, промо-механики точки) и 2026-09-19 (чипы типов убраны с витрины —
> app d8c3037, минимум заказа энфорсится) и **2026-09-25** (дельта 23–25.09:
> лента акций SZ-075 — раздел ниже). Рабочая заметка (класс W), не канон.
> Проценты/суммы — ссылками на канон (`lovii_docs/canon/PARAMS.md`).
> Формат и правила — [README](README.md).
> **2026-11-17** (дельта 18.10–17.11: промо-бейджи RES-018, демо-каталог,
> лёгкая витрина `fields=photos`, A-2 — раздел ниже).
> **2026-11-24** (дельта 18.11–24.11: кэш витрины вариант C (TTL 45с),
> кэши городов/категорий, TTL промо-ленты 60с, b2b-мост инвалидации —
> раздел ниже).

## Дельта 18.11–24.11 (кэш витрины C, города/категории, TTL ленты)

- **Кэш витрины вариант C (22.11, core `0074617`, владелец 22.11, коллегия
  PASS, ревью approve; в проде с 23.11):** TTL 45 с, версионный ключ с
  возрастным бакетом (ключ стареет — промах раз в TTL), atomic lock,
  инвалидация observer'ом `MerchantOffer` + **расширение b2b-моста A1** —
  b2b при правке оффера дет инвалидацию через
  `CoreApiClient::invalidateStorefrontCatalogCache` (best-effort; b2b
  `982c855` — «доказанный независимый писатель»; DEBT — батчинг).
- **Кэши городов/категорий (22.11, core `58947b4` — A3/A9):** `/home` —
  кэш городов TTL 1800 (узкий select без удалённых lat/lon — фикс
  блокера ревью); `/stores` — кэш категорий TTL 7200. Тесты + ревью
  approve; в проде с 23.11.
- **TTL общей промо-ленты (21.11, core `288f07f` — P-01):** 60 секунд
  вместо «до конца часа»; часовое окно ротации сохранено через seed
  (формат `YmdH` в ключе) — правки акций отражаются на главной максимум
  через минуту (session `lovii-core/docs/sessions/129…`).
- Попутно: pint/rector-фиксы `StorefrontCatalogCache/MerchantOffer/
  GetHomeQuery` (`1fc17c1`/`c59e9c2`, 22.11).

## Дельта 18.10–17.11 (промо-бейджи, демо-каталог, лёгкая витрина, A-2)

- **Промо-волны 18–19.10 (staging):** RES-018 — витринные бейджи всех
  механик с канонной иерархией скидка→комбо→кэшбэк→часы→штампы, лимит 2
  (core `3330a44`); штампы «Каждый N-й — в подарок» на витрине (`5b74adf`,
  merge `32629fe`); поглощённые бейджи не показываются; срок акции в ленте
  из valid_until (app `64204f4`); багфиксы — бейджи и комбо выключенных
  правил гаснут сразу (isLive-фильтр `0a89cc3`, live-фильтр bundle/combo
  `cebc6cb`). **В-1 (19.10): old_price убран из покупательского API**
  (витрина/карточка/поиск/корзина; core `6325d02`; NaN на витрине от
  ушедшего поля исправлен — app `03a313c`; редактирование в b2b снято
  `ed7e0d4`). Промо-тур 18.10 (session 122, заказы 32–33, ФД 50026/27):
  группы «Пышки» были выключены → групповые акции молча не работали ни
  нигде (владелец: выключил сам намеренно; включены).
- **Демо-каталог витрины (19–20.10, core `c2cbbde` + волна):** сидер
  демо-каталога — планировщик staging, гейт «всё, кроме production»
  (`fa4bf34`), фото, телеметрия в Redis + `GET /api/v1/dev/demo-catalog-
  status` (`b190149`/`2fca43a`); job seed-staging снят (`a51ad47`).
- **Лёгкая витрина `?fields=photos` (07.11, core PR#40 `5353229`, session
  126):** `GET /api/v1/storefront?branch_id=X&fields=photos&per_page=N` —
  карточка только `id`+`image_url`; `pagination.total` — честное число
  видимых офферов (те же фильтры видимости: активные, в наличии, возрастной
  гейт, платформенные запреты); лёгкий путь пропускает дерево категорий
  (кэш 2 ч), комбо-EXISTS, промо-декоратор, eager-load requirements
  (−3–4 SQL на превью, ×10 на главный экран). Реализация:
  GetStorefrontCatalogQuery::execute(..., photosOnly) +
  countVisibleOffers() по индексу (merchant_id, is_active, is_available);
  ShowStorefrontController — детект fields=photos; when()-ветка
  StorefrontOfferCardResource; ApiResourceCollection::$cursorTotal;
  валидация `fields in:photos`; openapi.yaml задокументирован. App: PromoFeed
  ещё НЕ переведён (per_page=48 — счётчик «N товаров» обязан быть честным,
  PRODUCT_QUALITY_BAR; задача app в бэклоге).
- **Перф-кэши (06.11, core PR#39 `ddd1a11`):** кэш `/stores`,
  `/loyalty/promos`, `/popular-stores`; geo/reverse cache+timeout;
  FK-индекс merchant_delivery_zones(branch_id) — миграция
  `2026_11_06_000001`.
- **A-2 — единый scope `visibleOnStorefront` (15.11, core PR#42 — staging,
  session 127):** `MerchantOffer::visibleOnStorefront(?User)` (возрастной
  гейт is_restricted/min_age + паттерны config/restrictions.php, столбцы
  квалифицированы — работает и с join поиска); приватный applyRestriction-
  Filter и дубль паттернов из GetStorefrontCatalogQuery удалены;
  `shouldBeSearchable()` исключает restricted-офферы из индекса; БД-дубль
  /search/offers фильтрует гостевой уровень (роут публичный); карточка
  `GET /offers/{id}`: гость/паттерн — 404, взрослый с min_age — 200
  (ShowOfferController резолвит sanctum-гвард без auth-мидлваря —
  `$request->user('sanctum')`). Рекомендован reimport индекса
  (`scout:import "App\Models\Core\MerchantOffer"`) — не выполнялся (до
  него выдачу уже фильтрует БД-дубль). Паттерны restrictions на
  проде/стенде пустые — ветка проверена тестами.
- **app-волны витрины:** мок-картинки/лого-иконки full-bleed вместо букв
  (`cdd41b0`, 10.11 — требование владельца); D3-W2 витрина V-030..V-035 +
  спарк V-019/V-020/V-040..V-042 (21–22.10, арена); скелеты PromoFeed
  (V-043); prefetch точки на hover/тап + SWR-гидрат каталога/точки (TTL
  5 мин; session 173, 07.11); единый ритм главной ≥680 — колонка 1120,
  hero-тело 760 (session 174, 07.11).

## Что это

Покупатель видит локальные точки (магазины/общепит/услуги/клубы), открывает
карточку точки с товарами, ищет точки и товары. Витрина собирается из двух
каталогов: МСП (`merchant_offers` — создаются точками в b2b) и Kuper-импорт
(`catalog_products` — товары ритейла, привязанные к офферам).

## Путь покупателя (экраны lovii-app)

| Роут | Экран | Что показывает |
|---|---|---|
| `/` | HomeView (`modules/home-module/HomeModule.vue`) | «Популярные заведения» (чипы типов убраны 19.09), статичный баннер (3 webp без API — HomeBanner.vue:4–10), блок «Рядом с вами» из `near_you` |
| `/popular` | PopularStores (`modules/popular-stores/`) | лента «Популярные заведения», курсорная догрузка (PopularStores.vue:31–43) |
| `/stores` | StoresCatalog (`modules/stores-catalog/`) | список точек (чипы типов убраны 19.09), фильтр категорий; при вводе в «Магазин или товар» — debounce 1 с → поиск точек (CatalogSearch.vue:32–46) |
| `/stores/:id` | StoreModule (`modules/store-module/`) | карточка точки (логотип, статус открытия, дистанция, избранное, инфо-лист) + товары; teaser-точка — плашка «Скоро» вместо витрины (StoreModule.vue:22, 70–76) |
| `/stores/:id/product/:productId` | StoreProduct (`modules/store-product/`) | карточка позиции, ± корзина, рекомендации |

Поиск внутри точки — поле «Поиск в заведении» (StoreProducts.vue:113) →
`/search/offers` с `branch_id` (StoreSearch.vue:31–38).

## API (все публичные, без auth — lovii-core `routes/api.php:153–172`)

| Метод + путь | Контроллер | Отдаёт |
|---|---|---|
| GET `/v1/home` | ShowHomeController (api.php:164) | `cities`, `popular_stores`, `popular_restaurants`, `near_you` (HomeResource.php:35–40) |
| GET `/v1/popular-stores` | ListPopularStoresController | курсор `PopularMerchantResource` |
| GET `/v1/stores` | ListStoresController | курсор `StoreCardResource` + категории в `additional` (ListStoresController.php:54–55) |
| GET `/v1/merchants`, `/v1/merchants/{id}` | List/ShowMerchantController | `MerchantResource` (offset-пагинация); teaser-точка в карточке = 404 (ShowMerchantController.php:18–20) |
| GET `/v1/storefront?branch_id=` | ShowStorefrontController | **только** коллекция карточек товаров (ShowStorefrontController.php:31) |
| GET `/v1/storefront/info?branch_id=` | ShowStorefrontInfoController | `branch` (адрес, часы, min_order, дистанция), `merchant` (описание, телефоны, обложка), `delivery_options`, `categories` (строки 39–81) |
| GET `/v1/offers/{id}`, `/offers/{id}/recommendations` | Show/ListOfferRecommendations | полный оффер + `may_like`/`other_store` по 6 шт. |
| GET `/v1/search/offers`, `/v1/search/merchants` | Search*Controller | offset-пагинация; `q`, `branch_id`, `category_id`, `types[]` |
| GET `/v1/cities`, `/v1/cities/nearest` | — | города |

`types[]` валидируется `in:store,restaurant,services,club` (HasMerchantTypes.php:27–32).

## Бизнес-правила

### Гейт верификации витрины (`STOREFRONT_VERIFICATION_GATE`, config/storefront.php:27)
Три состояния (`app/Domain/Storefront/StorefrontState.php:11–21`):
- **Hidden** — нет апрува представителя: точка не показывается вообще;
- **Teaser** — апрув представителя есть, комплаенс (`partners.verified_at`) нет:
  видна в списках с плашкой «Скоро», товары/корзина закрыты;
- **Active** — верифицирована: всё доступно.

Логика: `MerchantVisibility` (`app/Domain/Storefront/MerchantVisibility.php`:
SQL-гейт :51–82, `allowsOrders()` :102–105, `state()` :111–143).
Исключения (всегда Active): `partner_id IS NULL` (:113) и Kuper-импорт
(`integration_entity_mappings.entity_type='retailer'`, :40, :75–80).
Применение: страница teaser-точки = 404 (GetStorefrontCatalogQuery.php:84–90),
в списках teaser виден, офферы/поиск товаров teaser не отдают; карточка товара
не Active = 404 (GetOfferQuery.php:20–24). Индексация поиска гейтится тем же
(`shouldBeSearchable()` у Merchant/MerchantOffer/CatalogProduct).

### Типы точек (merchant_type)
Enum `store | restaurant | services | club`, лейблы «Сети-ритейл / Общепит /
Услуги / Клубы» (`app/Domain/Merchant/Enums/MerchantType.php:9–33`).
**19.09 — чипы типов убраны с витрины** (решение владельца; app d8c3037,
merge 0973a77): на главной и в каталоге фильтров по типам больше нет,
`?types=`-чипы удалены. Бэкенд не тронут: `types[]` в API остаётся
(`HasMerchantTypes.php:27–32`), витрина без `types` отдаёт все типы
(GetStoresQuery.php:26–32). На главной `popular_restaurants` = только общепит
(GetHomeQuery.php:46–55). Впереди — динамические категории по тегам
(механику придумает владелец).

**Актуализация 29.09 (SZ-083, merge `a4300a8a`):** владелец отменил функционал
целиком — фильтр типов удалён и из ядра: трейт `HasMerchantTypes` удалён,
`types[]` в `/stores` и `/search/merchants` **тихо игнорируется** (параметр вне
контракта, не 422), `whereIn merchant_type` снят. Поле `merchants.merchant_type`
и данные остались (классификация, не фильтр). В app-ветке `audit-fixes-wave2`
чипы убраны дизайнером (0d1436d).

**Новые фильтры каталога точек (29.09, merge `7b112edf`):** «Самовывоз»
(`pickup`, флаг точки), «Доставка» (`delivery` — флаг + активная зона,
семантика чекаута), «Бесплатная доставка» (`free_delivery`), «за час»
(`fast_delivery`, обещанный максимум ≤ 60 мин), промо-механики точки из
раздела «Промо» кабинета: `cashback`/`promo`/`combo` (живые PromoRule:
окно дат, бюджет, скоуп филиала), сортировка `sort=newest` (свежие точки
сверху, тай-брейк по id для курсора). Поиск мерчантов: фильтр по точке в БД
(collection-движок), OR-фильтр T-025.

### Схема id
`/stores/:id` = **branch_id** филиала (`exists:merchant_branches,id`,
ShowStorefrontRequest.php:16; StoreModule.vue:31–45). Следствие коллизии
merchant/branch id — решено в SZ-005. `branch_id` в `MerchantResource` — первый
активный филиал, приходит только из поисковой выдачи (MerchantResource.php:32–36).

### «Открыто/закрыто»
Считает **API**: `WorkingHoursService::availability()` (WorkingHoursService.php:50–88).
Статусы: `open, closes_in, opens_at, opens_tomorrow, closed_until,
temporarily_closed` (BranchAvailabilityStatus.php:9–15); `closes_in` — за ≤60 мин.
Пустое расписание = «открыто» (:54–66). Клиент только рендерит (StoreInfoSheet.vue:18–46).

### Категории
- Витрина: дерево `catalog_categories` мерчанта (2 уровня), кэш 2 ч; показываются
  только категории с доступными офферами (GetStorefrontCatalogQuery.php:24, 146–157).
- Чипы категорий в списке `/stores`: `merchant_categories` (many-to-many);
  «взрослые» категории скрыты у гостей/до 21 (ListStoresController.php:43–66).

### Поиск (Scout/Meilisearch)
- Драйвер — `SCOUT_DRIVER` (дефолт `collection`, config/scout.php:25) — без env
  Meilisearch не включён. Индексы: `offers` (MerchantOffer), `merchants`,
  `catalog_products` (настройки scout.php:148–163).
- Поиск товаров: 1 запрос к Meili на (q, branch_id, category_id), до 96 id
  кэшируются 5 мин, страницы собираются из БД (SearchOffersQuery.php:19–66).
- Товары до ввода запроса в разделе поиска не показываются (решение владельца).
- Индексация: Scout сам переиндексирует при UI-сохранениях; массовые SQL-апдейты
  мимо моделей индекс НЕ обновляют (урок SZ-013).

### География
Явного `city_id` в витринных эндпоинтах нет: из координат берутся города в
радиусе `GEO_NEARBY_RADIUS_KM` (30 км, config/geo.php:7; FindNearbyCitiesQuery.php:44–65,
кэш 1 ч) → `whereIn(city_id)` (GetStoresQuery.php:57 и др.). `/v1/merchants`
фильтрует по slug города (ListMerchantsQuery.php:28–33).

### Инфо-карточка точки (`/storefront/info`)
`branch` (адрес, availability, готовые строки расписания, min_order, дистанция),
`merchant` (name, description, logo/cover, phone, support_phone, is_teaser),
`delivery_options` (захардкоженный enum: бесплатная/по городу/по России/самовывоз —
StorefrontDeliveryOption.php:9–27), `categories`. Клиент скрывает пустые поля
(StoreInfoSheet.vue:95–140).

## Чего нет / ограничения (факты)

- Рейтинги: `rating_avg/rating_count` отдаются API, но в UI карточек не рисуются.
- ~~Баннер главной — статичные картинки без API~~ — **заменён 24.09 лентой акций**:
  `PromoFeed` тянет `GET /loyalty/promos` (limit 10, ротация 6 с) и ведёт карточку
  на точку через `promoLink()` — только при `branch_id` от сервиса, иначе ссылка
  честно отсутствует (см. «Дельта 23–25.09»).
- `branch.badges` читается клиентом (StoreCard.vue:27–30), но бэкенд поле не отдаёт.
- Фото товара — только первое изображение `catalog_products.media`; своих фото у
  оффера нет; у карточки товара нет fallback-заглушки (ProductPreview.vue:61).
- Платформенный запрет товаров (SZ-016): механизм есть, список правил пуст
  (config/restrictions.php:40–46).
- `GET /home` отдаёт `cities`/`popular_restaurants`, но app их не использует
  (home-api.ts:9–13, home.store.ts:17–18).
- `GET /v1/storefront` отдаёт только офферы; app реально использует пару
  `/storefront/info` + `/storefront` («not described in openapi», store-api.ts:19–21).
- Возраст 18+/21+: гости не видят `is_restricted` офферы и взрослые категории
  (GetStorefrontCatalogQuery.php:253–276).
- Kuper-автоимпорт выключен (`INTEGRATIONS_ENABLED=false`).

## Дельта 23–25.09

### Лента акций главной + каталог конструктива (SZ-074/075, staging 24.09)

- **Лента:** публичный `GET /api/v1/loyalty/promos` — только опубликованные точкой
  акции (`storefront.publish`), ротация по часу, сужение `merchant_id`/`branch_id`
  (`ListPromosController.php:14–30`, `routes/api.php:217–221`). Каталог для
  конструктора групп — авторизованный `GET /api/v1/loyalty/catalog`: категории
  и товары точки с ценой (`price` из `merchant_offers`, `ListLoyaltyCatalogQuery.php:29–67`),
  право `merchant.update_profile` (`ListLoyaltyCatalogController.php:15–37`,
  `routes/api.php:312–313`).
- **Клиент:** `PromoFeed` на главной (`HomeModule.vue:51–52`) — скелетон/ошибка/ретрай,
  ротация 6 с (`PromoFeed.vue:44–57`); клик — `router.push(promoLink())`, ссылка
  только при `branch_id` (`promos.ts:10–24`). Экран «Промо» в кабинете МСП —
  маршрут `MspLoyalty` (`router/index.ts:785–786, 833–834`).
- **Числа:** проценты выгоды/скидок — ссылками на канон (`PARAMS.md`); в коде
  только округление подписи (`promos.ts:27–35`).

## Кандидаты в «не хватает» (решает владелец)

1. ~~Серверная проверка `min_order_amount`~~ — **сделано 18.09** (№1 BACKLOG_REVIEW,
   см. [02](02-korzina-checkout.md) «Минимум заказа»); витринные ресурсы отдают
   `min_order_amount_effective[_rubles]` (StoreCard/NearbyBranch/StorefrontInfo
   считаются через MinOrderPolicy).
2. Рейтинги и бейджи точек — данные есть, UI нет (или убрать из API).
3. `delivery_options` в инфо-карточке захардкожен и не связан с реальными
   тумблерами доставки точки (`delivery_available/pickup_available`).
4. Единый контракт витрины: `/storefront` отдаёт только офферы — openapi расходится
   с фактом; либо довести комбинированный ответ, либо описать split.
5. Зона по городу: выборка «городов в радиусе 30 км» — сегментация по городам
   фактически по координатам; для франшизы (гео-изоляция) нужен явный скоуп (C-1).
6. Динамические категории на витрине по тегам merchants (вместо убранных чипов
   типов) — механику определяет владелец.

## Сверка владельцем

(пока пусто)
