# 15. Безопасность и доступы — как есть

> Модуль создан 2026-10-05 после первого честного аудита безопасности
> (OTP-каналы, доступы, финансы). **Живой источник истины по безопасности —
> приватный репо [`lovii-tech/security`](https://github.com/lovii-tech/security)**
> (локально `~/LOVII/lovii-security`): этот модуль — срез «как есть» на дату,
> детали и актуальные матрицы — там.

## Правило связки (принято владельцем 05.10)

При каждом обновлении as-is/ (новый статус-срез, актуализация модулей) агент
**забегает и в lovii-security**: проверить, не устарели ли ACCESS-MATRIX,
DECISIONS, FINDINGS; при изменении доступов/секретов/стендов — обновить оба
места одним заходом. Обратное тоже верно: изменение в lovii-security
отражается здесь при следующем срезе.

> **2026-11-17 (внешний агент):** контур §8 запрещает правки вне as-is/ —
> связка с lovii-tech/security за этой итерацией **не выполнена**; координатору
> проверить ACCESS-MATRIX/DECISIONS на события дельты (CI → fonotext, снятие
> CHUWI, инцидент 16.11, required reviewers ×4).
>
> **2026-11-24 (внешний агент):** связка снова не выполнена (тот же контур
> §8); координатору проверить ACCESS-MATRIX/DECISIONS на события дельты
> (прод-релиз 23.11 без PR — прямыми release-коммитами в master, CI-opt
> волна 1 ×4).

## Дельта 18.11–24.11 (релиз без PR, required reviewers — перепроверка)

- **Прод-релиз 23.11 — БЕЗ PR и без required reviewers:** staging→master
  прямыми release-коммитами (core `ec78e1a`/`ed090b7`, app `6b27187`/
  `83612e8`, b2b `88a278b`; PR за дельту — 0, кроме dependabot #126 app).
  Связка с §15: PR-контур (ревью) фактически не применялся; приёмка —
  владельцем 23.11 («го»), конфликт 16.11-revert пере-принят
  санкционированно. **Required reviewers на environment `production` —
  проверено 24.11 внешним агентом через GitHub API (lovii-core: 
  protection_rules `[]`, reviewers `null`, rulesets пусто) — ПО-ПРЕЖНЕМУ не
  установлены** 🔴 хвост Ф0/инцидента 16.11 остаётся у владельца.
- **dependabot:** PR #126 (app, 23.11, minor/patch группа ×17) — открыт,
  прогон failure 7.3м; ревью за координатором.
- Ротация секретов MAX/TG/VK + 🔴 токена @axiiomru_bot (V3-01) — за дельту
  **не подтверждена** ⚠️ — остаётся за владельцем.

## Дельта 18.10–17.11 (CR-P1-1/P1-2, PHP 8.5.12, CSP, RBAC, Ф0-гейт)

- **CR-P1-1 — RCE через загрузку аватара (core, 21.10, `9fbc1f7`, PR#28 →
  прод PR#31):** GD-перекодирование изображения, серверное имя файла,
  nginx-щит на /storage (запрет исполнимых payloads в storage).
- **CR-P1-2 — auth-bypass через forged otp-verified (b2b, 21.10, `f288362`,
  PR#14 → прод PR#18):** Livewire-событие otp-verified подделывалось —
  закрыто серверным маркером OTP-сессии.
- **PHP 8.5.12 — PHP2Shell RCE (CVSS 9.2; CVE-2026-109618/109619):** патчи
  приготовлены 21.10 (образы запинены: core `87ac7ec`, b2b `f53412a`,
  admin `71c5765`), **выкачаны в прод 23–24.10** (релизы core PR#32 / b2b
  PR#19 / admin PR#5+#6; `php -v` проверен живьём на staging и проде).
  Попутно: admin base без pecl + phpredis (`b81599d` — мёртвый прокси
  больше не нужен), GD `--with-webp`, BUILD_HTTP_PROXY вычищен из env
  admin/b2b-staging, GHCR-токен через stdin в ci.yml (`b4758cc`).
- **app-харденинг (20.10, кодовый аудит D1/CA):** CSP Report-Only с
  allowlist + `/csp-report`, COOP/CORP, снят deprecated X-XSS-Protection
  (`f0f2a74`); axios-таймаут 20 с (`29a3e6c`); **SEC-01: Yandex-ключ
  `VITE_YANDEX_MAP_API_KEY` переведён из vars в secrets** (`a615d4a`) +
  гард required build inputs; GHCR-теги по окружениям вместо общего
  :latest (`0ab678e`); dependabot weekly (`818a6c1`).
- **RBAC админки (15.11, admin PR#7 `c45a2c4` — staging):** пермиссии
  Block:User / WalletAdjustment:User / Retry:Order / Cancel:Order (только
  super_admin) + гард удаления себя/последнего супер-админа — детали
  [10](10-admin.md).
- **CI/CD (канон — ревизия 16.11):** раннеры fonotext ×2 (t-ai); CHUWI
  снят 03.11; runner-контейнеры прода — изолированный резерв (R-3.1), dind
  up 6+ нед; PR-прогоны — ubuntu-latest; деплой — pull ghcr по SHA.
  env-diff v3 (SZ-089 guard: один inspect на сервис, 7м12с→8с). 🔴 NTP-крон
  на t-ai не трогать (хостер закрыл NTP — OAuth раннера).
- **🔴 Required reviewers на environment `production` ×4 НЕ установлены** —
  после Ф0 (17.11) `workflow_dispatch` с input SHA даёт любому
  write-коллаборатору прямой прод-деплой (protection_rules пустые ×4;
  session 128; задача владельца). **Перепроверено 24.11 через GitHub API —
  по-прежнему пустые** (lovii-core environments/production: rules `[]`,
  reviewers `null`; rulesets — пусто).
- **Инцидент 16.11 (см. [14](14-prod-sostoyanie.md)):** самовольный
  прод-релиз ×4 + полный откат revert-коммитами; записей в прод-БД ноль;
  законы владельца: прод только через «го», коллегия решает сама
  (ADR-0002).
- Ротация секретов MAX/TG/VK + webhook secret + 🔴 токена @axiiomru_bot
  (V3-01) — за дельту **не подтверждена** ⚠️ (следов в репо/каноне нет) —
  остаётся за владельцем. Открыты V2-11 (UI pull-заявки и ПЭП), V2-07/08
  (актор/роли — развилки владельца).
- **A-2 (15.11, staging):** возрастной/запретный гейт витрины
  распространён на поиск и карточку оффера (scope
  `MerchantOffer::visibleOnStorefront`; карточка — 404 гостю/паттерну) —
  контент-безопасность витрины.

## Дельта 08–12.10 (арена-этап B, filter-repo истории, CHUWI)

- **Этап B арены «безопасность» (11–12.10) — 6×P1 закрыты**
  (регламент и карта — `workspace/ARENA-STATUS.md`):
  - **B03 (эксплуатируемое — закрыто хотфиксом):** `TBankSignature::generate`
    копировал Password из payload ПОВЕРХ серверного секрета → атакующий со
    своим Password считал валидный Token, legacy INCOMING принимал подделку.
    Хотфикс core session 109 (`5d314ed`): Password исключён из подписываемых
    полей (`app/Domain/Payment/Services/TBankSignature.php:23`), legacy при
    настроенном bearer отклоняется, пустой секрет = 403. Живые пробы фейкового
    legacy payload → 403 на staging И проде.
  - **B04 (секреты в git):** tracked `.env.bak-mockdemo` содержал
    MAX/TG/VK-боты и webhook secret, СОВПАДАЮЩИЕ с продом. Удалён из дерева
    (a90d239), **история lovii-core переписана filter-repo + force-push**
    (staging+master, 34 ветки/теги удалены, рабочие копии очищены, gc;
    снапшот арены пересоздан orphan'ом). Дерево байт-в-байт то же, SHA
    сместились. **Осталось за владельцем:** ротация секретов MAX/TG/VK +
    webhook secret (перед автовыплатами), при желании — запрос GitHub
    Support на GC недостижимых объектов.
  - **B02:** OTP dev-байпас fail-closed — **дефолт в конфиге теперь false**
    (config/otp.php:18; было true), на production запрещён независимо от
    флага, dev-контроллер с двойным гардом. Проба: прод dev/otp/last-code → 404.
  - **B06:** списание баллов — повторная проверка остатка под row-lock
    (конкурентный перерасход закрыт), +2 race-теста.
  - **B05 (admin):** HasPageShield на страницах PaymentChannel/BankTransit
    (default-deny, super_admin через Gate::before; admin `4b23411`). Model
    policies на финансовые ресурсы — отдельная задача (бэклог).
  - **B01 — продуктовое решение владельца (вариант C):** риск первого
    бинда мессенджера принят (кто первым открыл deeplink — получает коды
    для телефона); SMS-подтверждение бинда — при выходе на обороты,
    обязательно ДО автовыплат. Вшито комментарием в SendOtpAction (staging),
    зафиксировано в каноне FINDINGS F-084.
  - Снято ареной: avatar-RCE (Laravel-валидация блокирует php-расширения).
- **Аудиты срезов 2–4 (11.10) тоже закрыли проблемы безопасности:** 4×P1 платежей
  (идемпотентность, гард джобы, Confirm-гейт, GetState→503), AUD-01/02
  nginx security-заголовки (все 5 + geolocation=(self) — в релизе 12.10).
- **Выплаты — security-контроли G15/G18/G21 (session 113, staging, 12.10 12:51 МСК):**
  G15 — исполнение только по манифесту prepare→approve другим актором→execute --batch;
  self-approve запрещён, состав/чексумма и актуальность получателей перепроверяются,
  изменение строки инвалидирует approval; G18 — first-payout/daily-cap аномалии
  переводят выплату в hold, ручной release допускает только актор с причиной; G21 —
  проверка целостности подписанного ПЭП перед выплатой + ремонт отсутствующих отчётов.
  Пороговые значения аномалий — за владельцем, по умолчанию выключены; UI манифестов
  (admin Filament) ещё не реализован. Гейт CHUWI full: 1769 тестов. Источники: [session 113](https://github.com/lovii-tech/lovii-core/blob/staging/docs/sessions/113-g15-g21-approvals-anomalies-pep.md),
  [merge d17c827d](https://github.com/lovii-tech/lovii-core/commit/d17c827d),
  [изменение c39a0591](https://github.com/lovii-tech/lovii-core/commit/c39a0591),
  [`workspace/status.md`](../workspace/status.md), [`workspace/ARENA-STATUS.md`](../workspace/ARENA-STATUS.md).
- **Сборочная станция CHUWI `gostiny-build` (10.10):** домашний мини-ПК,
  Ubuntu Server 24.04.5, Docker 29.1.3, Actions-раннер v2.337.0 (systemd,
  лейбл `gostiny-ci-build` — **только сборки/гейты, деплой — прод-раннеры
  SRV**; зарегистрирован от аккаунта bestdeejay — админа org). Гейт
  `chuwi-core-tests.sh` (~2:15, полный набор). Канон
  `canon/CHUWI_BUILD_STATION.md` + секретная дока на самой станции.
  Третий носитель бэкапов: rsync-pull, retention 14.
- **Моки внешних сервисов публичны** (`rucorp/mock-services`, v0.5.0 в GHCR):
  ЮKassa #33 и АТОЛ direct v4 #34 приняты ([PR #35](https://github.com/rucorp/mock-services/pull/35),
  `a4b62d0`; [PR #38](https://github.com/rucorp/mock-services/pull/38), `ad25b0e`);
  major-остаток #36 закрыт ([PR #39](https://github.com/rucorp/mock-services/pull/39),
  `fb732c9`), #37/minors принят ([PR #40](https://github.com/rucorp/mock-services/pull/40),
  `037c47f6`), реестр #15 закрыт 38/38. Контур: банки 2/5 (Т-Банк, ЮKassa),
  кассы 2/4 (Ferma, АТОЛ); следующий банк — Альфа, [issue #41](https://github.com/rucorp/mock-services/issues/41) открыт.
  Источник текущего состояния — [`workspace/status.md`](../workspace/status.md).
- **Открытые хвосты безопасности (обновление списка 05.10):** ротация
  MAX/TG/VK + webhook secret (B04) — главный; SMS-бинд (F-084) — до
  автовыплат; TG-токены orders/support (выдать в @BotFather → вернуть
  поллеры); ревизия SSH-ключей (подтвердить admin@axiiom.ru, судьба
  turok-ключей); Green API из prod-env — окно обслуживания; model policies
  админки на финресурсы; EXPLAIN-индексы orders (копия БД CHUWI).

## Факт на 2026-10-05 (дельта 07.10 — ниже)

### OTP-каналы

- Прод: **MAX + Telegram + VK**, байпас выключен (`OTP_DEV_BYPASS=false` —
  код 1234 отклоняется, dev-роут не зарегистрирован). Боты: MAX
  `id7842223709_bot`, TG `loviiru_bot`, VK-сообщество 230580839.
- Staging: **только MAX + Telegram** (стендовые боты `_2_bot`/`axiiomru_bot`)
  **+ dev pass 1234**. VK убран (решение владельца: VK — только прод).
- SMS/call/whatsapp — заглушки (код в лог), скрыты от пользователя везде.
- Green API — **не используется** (легаси; доставка через официальный Bot
  API). Креденшелы вычищены из staging, из prod — в окне обслуживания.

## Дельта 07.10

- **lovii-security почищен filter-repo:** SOCKS5-креды вычищены из истории,
  хэши коммитов сместились (последний — `623369c`, F-082: SVC-таблица
  lovii-deploy, зеркала compose, тест); **бэкапы в /tmp подлежат удалению
  после ротации кредов**. Провайдер прокси 83.171.233.222 — мёртв.
- **Telegram — напрямую по IPv4 без SOCKS5 (06.10):** DNS отдаёт только AAAA
  → пин extra_hosts + NO_PROXY в compose, фолбэк http_proxy убран из
  telegrambots.php. MAX-OTP жив (NO_PROXY=…platform-api2.max.ru).
- **Волна 1 аудита CI/CD (05.10, канон `canon/CI_RUNNERS_SELFHOSTED.md`):**
  деплой-ключ стирается с раннера после деплоя, `permissions: contents: read`,
  деплой-джобы не отменяются, деплоится проверенный `DEPLOY_SHA`, known_hosts
  из переменной `DEPLOY_HOST_KEY`, actions с SHA-пинами, PR-прогоны на
  ubuntu-latest (не на прод-раннерах). Менять ci.yml/compose — только через
  репо, никогда руками на сервере.
- **F-082 (07.10):** три TG-поллера на одном токене → один long-poller otp,
  orders/support за профилем `telegram-extra` (core `c7a635ff`); на проде
  лишние поллеры остановлены docker stop до промоушена staging→master.
- Решение владельца 05.10 (исполнено, core `4778520e`): staging = только
  мок-банк + dev pass, `bank-prod` запрещён кодом; боевые OTP/VK — только прод.

### Финансы и выплаты

- Деньги с населения не принимаем до 54-ФЗ/оферты/возвратов (канон; первый
  боевой платёж 04.10 — приёмка контура, не старт приёма от населения).
- Выплаты: **только личное участие владельца** — `payouts:push-daily` /
  `payouts:execute` в кроне отсутствуют (операторские команды), pull гейтится
  подпиской/ПЭП/блокировкой долгов. Токен nominal-accounts — ожидается от
  банка, выпускается на владельца.

### Staging — небезопасный контур (решение владельца 05.10)

- Staging = **только мок-банк и dev pass**, никаких боевых значений.
  Исполнено: `PAYMENTS_FAKE=true`, боевые терминалы Т-Банка/e2c/T-API вычищены
  из staging .env, `bank-prod` запрещён в среде staging кодом
  (lovii-core 4778520e, CI 🟢), БД каналов = `staging-mock`.

### Доступы (полная матрица — lovii-tech/security → ACCESS-MATRIX.md)

- GitHub org `lovii-tech`: bestdeejay-design (владелец), nokimaro (Nik Dm —
  ведущий программист, admin на боевых репо).
- Сервер 89.19.223.16 (прод + staging + CI + gateway на одном хосте): 9
  SSH-ключей; nikdm подтверждён владельцем; `admin@axiiom.ru` — предположительно
  владельца; 2 ключа `*turokserials-api` — от co-located проекта nokimaro
  (TurokTV-парсер, **пока оставлен как есть** — решение владельца 05.10).
- Правила для агентов/людей — lovii-tech/security → RULES.md.

### Открытые хвосты безопасности (пересекается с ТД-12)

1. Ревизия SSH-ключей: подтвердить `admin@axiiom.ru`, решить судьбу
   turok-ключей (владелец уточняет), закрыть ключи `command=`/`restrict`.
2. Green API из prod .env — окно обслуживания.
3. Ротация webhook-секретов MAX/VK (ТД-12) — переиспользованы со staging.
4. nokimaro admin в GitHub = код на прод-раннерах — рассмотреть read для
   его роли.
5. Ревизия учёток Filament-админок на проде.

Источники аудита: `lovii-tech/security/docs/FINDINGS-2026-10-05.md`,
`DECISIONS-2026-10-05.md`; session 091 `lovii-core`.
