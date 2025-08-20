ПРОМТ ДЛЯ РАЗРАБОТКИ: Telegram‑бот + Мини‑приложение каталога товаров и услуг с оплатами, бронированием, аукционами и розыгрышами

0) Цель

Создать Telegram‑бота с Mini App (WebApp), который даёт бизнесам витрину товаров и услуг, оплаты (ЮKassa), бронирование услуг по настраиваемому календарю слотов, постинг карточек в группы/каналы/ЛС, аналитику, отзывы, а также доп‑модули: аукционы (привязываются к карточке товара) и розыгрыши. Платформа монетизируется через тарифы (Basic/Plus/Pro) с 14‑дневным пробным Pro. Все интеграции должны настраиваться максимально просто.

⸻

1) Роли и сценарии
    •    Покупатель (юзер Telegram): листает каталог в мини‑приложении, покупает товары, бронирует услуги по слоту, участвует в аукционах и розыгрышах, оставляет отзывы.
    •    Бизнес (владелец магазина): добавляет товары/услуги, управляет ценами (нал/безнал), наличием, расписаниями слотов, запускает аукционы/розыгрыши, публикует карточки в группы/каналы/ЛС, подключает ЮKassa, CRM, кассы/1С, получает заказы, видит аналитику.
    •    Менеджер: видит уведомления при старте оформления и после оформления, подтверждает наличные/офлайн оплату, ведёт сделки в CRM.
    •    Админ платформы: управляет тарифами, биллингом (приём платежей за тарифы на самозанятого), лимитами, модерацией.

⸻

2) Платформы и стек (рекомендация)
    •    Bot backend: Python 3.11+, Aiogram 3, FastAPI (для API Mini App), SQLAlchemy, Alembic, Redis (кэш/очереди), Celery/RQ (фоновые задачи), pydantic, httpx.
    •    DB: PostgreSQL (строгая мультитенантность), Redis.
    •    Mini App (WebApp): React + Vite/Next.js, Telegram WebApp SDK, i18n (react‑i18next).
    •    Интеграции: ЮKassa (платежи), amoCRM, Bitrix24, 1С/ККТ (через отдельный адаптер), SMS‑провайдер (плагинно, можно начать с Telegram‑уведомлений).
    •    Хостинг/DevOps: Docker, compose, .env, миграции Alembic, CI/CD, Sentry/Loguru.

⸻

3) Мультитенантность (очень важно)

Каждая сущность в БД имеет business_id. Любой запрос фильтруется по business_id. Для Postgres можно включить Row‑Level Security (RLS) с current_setting('app.business_id'). Любые фоновые воркеры тоже устанавливают контекст business_id. Так исключаем смешивание данных разных бизнесов.

⸻

4) Функциональные блоки

4.1 Каталог
    •    Товары: название, описание, фото/видео, категории/теги, две цены (наличные/безнал), валюта, SKU/вариации, остатки (инвентарь), флаги “акции/скидки/хит”.
    •    Услуги: название, описание, фото/видео, две цены (нал/безнал), валюта, календарь слотов (см. ниже).
    •    Купон/скидки (начать минимально).
    •    Отзывы: рейтинг, текст, медиа, модерация.
    •    Публикация: постинг карточки в видео/фото‑формате в группы/каналы/ЛС с минимальными кнопками:
    •    Для товара: одна кнопка “Купить” → открывает Mini App с карточкой товара.
    •    Для услуги: одна кнопка “Бронировать” → Mini App → календарь слотов.
    •    Никаких “обновить время/ставки” вне аукционов. Эти кнопки только в аукционных постах.
    •    Личная ссылка магазина: t.me/<bot>?start=shop_<shop_id> (и короткая витрина в WebApp), UTM‑метки.

4.2 Календарь услуг (слоты)
    •    Бизнес задаёт гибкий шаблон слотов (пример: “каждый день с 10:00 до 20:00, слот 1 час” или вручную по дням). Не “корсетный” — владелец сам задаёт тайминг и частоту.
    •    Генератор слотов формирует окна на неделю/месяц вперёд.
    •    Слот: время начала/конца, ёмкость (1 или N), статус (доступен/занят/блок).
    •    Клиент видит доступные слоты, бронирует.
    •    Конкурентность: бронирование → транзакция в БД (SELECT FOR UPDATE), уменьшение остатка слота, таймаут на оплату, откат при отмене/истечении.
    •    Таймзона на бизнес (по умолчанию локальная, задаваемая в настройках).

4.3 Инвентарь/остатки (товары)
    •    На карточке/вариации храним stock_qty.
    •    При оформлении заказа резерв (TTL, напр. 15 мин) → после успешной оплаты уменьшаем окончательно; при отмене/таймауте возвращаем.
    •    Блокировка повторной продажи, если stock_qty == 0 (стоп‑продажи).
    •    Порог “мало” для подсказок.

4.4 Оплаты
    •    Платежи за тарифы (монетизация платформы): принимает самозанятый владельца платформы.
    •    ЮKassa: создаём платёж → редирект/виджет → webhooks → активируем/продлеваем подписку.
    •    Тарифы: Basic/Plus/Pro, 14 дней Pro trial, автопереход на Basic после трiala (либо блок и нотификация).
    •    Платежи за товары/услуги (для бизнесов):
    •    ЮKassa бизнеса (ИП/ООО/самозанятый) — подключает сам через простую форму (Shop ID/Secret/Касса), webhooks на наш backend.
    •    Наличные / офлайн: покупатель выбирает способ “наличные/перевод вручную”; заказ получает статус awaiting_cash; менеджеру летит уведомление; после получения денег менеджер подтверждает → заказ становится paid и при необходимости пробивается чек через кассу/1С (интеграция).
    •    Две цены на карточке: price_cash и price_noncash (показываем обе или выбранную в зависимости от способа оплаты).
    •    Статусы Payments/Orders: created → awaiting_payment → paid → canceled/expired/refunded. При смене статуса — нотификации.

4.5 Уведомления менеджеру
    •    Событие 1: клиент начал оформление (открыл checkout / выбрал слот) — отправить Telegram в выделенный чат менеджера/менеджеров (per business).
    •    Событие 2: клиент завершил оформление — отправить Telegram (и опционально SMS).
    •    Антиспам/дедупликация (не слать “начал” слишком часто одному и тому же менеджеру; слип 2–5 минут).

4.6 Аукционы (доп‑модуль, привязаны к товару)
    •    Аукцион создаётся из карточки товара: стартовая цена, шаг/шаги (или список), стоп‑цена (если достигнута — моментальное завершение), длительность, время начала/окончания, флаг anti‑sniper (единоразовое продление в финале).
    •    Постинг аукциона в группы/каналы/ЛС:
    •    Кнопки ТОЛЬКО для аукциона: +шаг(и), ♻️ обновить, ⏳ таймер, 📑 правила/предупреждение, 🔔 уведомить о завершении.
    •    В ЛС владельца дополнительно должна всегда быть кнопка “📤 Поделиться” (switch_inline_query) — для быстрой публикации в разные чаты.
    •    В подписи статично показывать: описание, длительность, старт, окончание, стартовую цену, стоп‑цену (+ короткое понятное пояснение), краткий список шагов (если есть), историю ставок.
    •    Завершение: топ‑3 победителя (🥇🥈🥉), фиксация результата, уведомления.
    •    Пагинация списка ставок в ЛК владельца.
    •    Вне аукционов кнопки “обновить/таймер” не показывать.

Короткое предупреждение (вместо “Правил”):

📌 Важно:
• Не нажимайте кнопку ставки без необходимости — делайте ставку, только если готовы купить.
• Побеждает максимальная ставка на момент завершения.
• При достижении стоп‑цены торги завершаются мгновенно.

4.7 Розыгрыши (доп‑модуль)
    •    Розыгрыш привязан к товару (или призу), условие участия — подписка/вступление/клик.
    •    Время старта/конца, победитель(и) выбираются fair‑рандомом, протоколируем seed.
    •    Публикация в чаты/каналы; аналитика переходов и участия.

4.8 Аналитика
    •    События: показ карточки, клик “Купить/Бронировать”, старт чекаута, выбор оплаты, успешная оплата, отказ, отмена, бронирование слота, переходы по личной ссылке магазина, UTM/реф.
    •    Разрезы: по источнику (группа/канал/ЛС/mini‑app), по товару/услуге, по кампании/UTM.
    •    Дашборды в ЛК бизнеса.

4.9 Тарификация (Basic/Plus/Pro + 14‑дневный Pro trial)
    •    Basic: базовый каталог/постинг/наличные/инвентарь, простая аналитика.
    •    Plus: + ЮKassa для бизнеса, отзывы, расширенная аналитика, экспорт.
    •    Pro: + CRM (amo/Bitrix), 1С/кассы, аукционы/розыгрыши, мульти‑менеджеры, сегментация.
    •    Trial Pro 14 дней: все Pro‑фичи; по истечении — даунгрейд или блок до оплаты; уведомления заранее.
    •    Платёж за тариф идёт на реквизиты платформы (самозанятый), автопродление (рекуррент, если возможно у ЮKassa), либо инвойс на оплату.

4.10 Простота интеграций
    •    Мастер‑настройка с пошаговыми экранами:
    1.    ЮKassa: ввести ShopId/Secret → тестовый платеж → готово.
    2.    CRM (amo/Bitrix): OAuth в 2 клика, подсказка вебхуков/полей.
    3.    1С/ККТ: указать endpoint/ключ → тестовый чек.
    •    Валидации и тестовые кнопки “Проверить интеграцию”.

4.11 Многоязычие (3 языка, переключаемые)
    •    Поддержать минимум RU/EN/… (укажи третий язык по проекту).
    •    Все тексты через i18n (локализационные JSON/PO), выбор языка в настройках бизнеса и автодетект у клиента (из Telegram locale).

4.12 UI/UX
    •    Стиль Telegram (компоненты, отступы, шрифт, режим тёмный/светлый).
    •    Карточки товаров/услуг/аукционов — визуально чистые, с крупным CTA.
    •    Для постинга в чаты — только одна кнопка (Купить/Бронировать) для обычных карточек, и аукционные кнопки — только у аукционов.

⸻

5) Архитектура и файлы

5.1 Структура репо (пример монорепо)

/app
  /bot                # Aiogram
    bot.py
    /handlers
      start.py
      catalog.py
      orders.py
      bookings.py
      auctions.py
      raffles.py
      admin.py
      settings.py
      webapp_entry.py
    /keyboards
      reply.py
      inline.py
    /utils
      rate_limiter.py
      caption.py
      text.py
      time.py
      payments_yookassa.py
      crm_amocrm.py
      crm_bitrix.py
      kkt_1c.py
      analytics.py
      inventory.py
      slots.py
      notifications.py
      deeplink.py
    /middlewares
      tenant.py        # прокидывает business_id
    /states
      create_product.py
      create_service.py
      create_auction.py
    /config
      settings.py      # pydantic BaseSettings
  /webapp             # React/Next + Telegram WebApp SDK
    /src
      /pages
      /components
      /i18n
      /api
  /api                # FastAPI для WebApp и вебхуков ЮKassa/CRM
    main.py
    /routes
      payments.py
      catalog.py
      orders.py
      bookings.py
      auth.py
      auctions.py
      analytics.py
      webhooks_yookassa.py
    /services
    /schemas
    /middlewares
  /db
    /migrations       # Alembic
    schema.sql
  /infra
    docker-compose.yml
    Dockerfile.bot
    Dockerfile.api
    Dockerfile.webapp
.env.example
README.md

5.2 Схема БД (основные таблицы, все с business_id)
    •    businesses(id, owner_user_id, name, tz, lang, plan, trial_end_at, created_at)
    •    users(id, tg_id, username, lang, created_at)
    •    managers(id, business_id, tg_id, role, is_active)
    •    shops(id, business_id, slug, title, description, theme, logo)
    •    products(id, business_id, title, description, price_cash, price_noncash, currency, media, category_id, is_active)
    •    product_variants(id, product_id, sku, attrs_json, price_cash, price_noncash, stock_qty)
    •    services(id, business_id, title, description, price_cash, price_noncash, currency, media, is_active)
    •    service_slot_templates(id, business_id, service_id, rule_json)  // правила генерации
    •    service_slots(id, business_id, service_id, start_at, end_at, capacity, booked, status)
    •    orders(id, business_id, user_id, type(product|service), status, payment_method(cash|yookassa), amount, currency, created_at, paid_at, canceled_at)
    •    order_items(id, order_id, product_id NULL, service_id NULL, variant_id NULL, qty, price_cash, price_noncash)
    •    payments(id, business_id, order_id, provider(yookassa|cash), provider_id, status, amount, meta_json, created_at)
    •    inventory_reservations(id, business_id, product_id/variant_id, qty, order_id, expires_at, status) // для TTL‑резерва
    •    auctions(id, business_id, product_id, start_price, bid_step, bid_steps_csv, stop_price, started_at, ends_at, duration_min, anti_sniper_used, is_finished, winners_json)
    •    bids(id, business_id, auction_id, user_id, amount, created_at)
    •    raffles(id, business_id, product_id, starts_at, ends_at, winners_count, status)
    •    raffle_entries(id, business_id, raffle_id, user_id, created_at)
    •    reviews(id, business_id, user_id, product_id/service_id, rating, text, media, status)
    •    integrations_yookassa(id, business_id, shop_id, secret_key, test_mode)
    •    integrations_crm(id, business_id, type(amo|bitrix), creds_json)
    •    integrations_kkt(id, business_id, endpoint, token, mode)
    •    plan_subscriptions(id, business_id, plan, status, next_renewal_at, created_at)
    •    plan_invoices(id, business_id, plan, amount, currency, payment_id, status, created_at)
    •    analytics_events(id, business_id, user_id NULL, type, source, campaign, data_json, created_at)
    •    notifications_settings(id, business_id, manager_chat_id, notify_on_start, notify_on_complete)
    •    posts(id, business_id, entity_type(product|service|auction|raffle), entity_id, chat_id, message_id, inline_message_id, created_at)
    •    webhooks_outbox(id, business_id, target, payload_json, retry_count, status)

Индексы по business_id, внешним ключам, статусам, времени.

⸻

6) Ключевые бизнес‑правила

6.1 Постинг карточек
    •    Товар → клавиатура: [Купить] (deep‑link в Mini App на карточку).
    •    Услуга → клавиатура: [Бронировать] (deep‑link на календарь).
    •    Никаких кнопок “♻️/⏳” в этих постах (исключительно для аукционов).
    •    Аукцион → +шаг, ♻️, 📑, ⏳, 🔔, и в ЛС владельца всегда [📤 Поделиться].

6.2 Инвентарь
    •    Резерв при оформлении; TTL (напр., 15 мин); успешная оплата → списываем; отмена/экспирация → возвращаем.

6.3 Оплаты и цены
    •    Две цены (нал/безнал) на карточке; способ оплаты выбирает клиент в чекауте.
    •    Наличные → awaiting_cash → подтверждение менеджером → paid.
    •    ЮKassa → webhooks → paid при успехе; ошибки → откат резерва.

6.4 Календарь слотов
    •    Гибкая генерация по правилам (JSON: дни недели, диапазоны времени, длительность слота, исключения).
    •    Бронирование слота уменьшает capacity.booked; отмена → откат.

6.5 Аукционы
    •    Стоп‑цена: “максимальная цена; как только ставка достигает этой суммы — аукцион завершается мгновенно.”
    •    Anti‑sniper: однократное продление на N сек, если ставка в последние M сек.
    •    История ставок с пагинацией в ЛК владельца.
    •    По завершении фиксация призёров (🥇🥈🥉), рассылка уведомлений.

⸻

7) Уведомления (менеджер)
    •    При старте оформления: “Пользователь X начал оформление товара/услуги Y” (с ссылкой на сущность).
    •    При завершении: “Заказ #N оформлен, сумма …, способ оплаты …”.
    •    Канал уведомлений: Telegram (чат менеджера), опционально SMS (интерфейс провайдера абстрагировать).

⸻

8) API контракты (FastAPI, примеры)

8.1 Создать заказ (товар)

POST /api/orders

{
  "business_id": "uuid",
  "user_tg_id": 123456,
  "items": [{"product_id": "uuid", "variant_id": "uuid", "qty": 1}],
  "payment_method": "cash|yookassa"
}

Ответ: { "order_id": "uuid", "status": "awaiting_payment", "payment_url": "…" }

8.2 Забронировать слот

POST /api/bookings

{
  "business_id": "uuid",
  "service_id": "uuid",
  "slot_id": "uuid",
  "payment_method": "cash|yookassa"
}

8.3 Webhook ЮKassa

POST /api/webhooks/yookassa — валидируем подпись, меняем статус payment/order, триггерим чек/CRM/уведомления.

⸻

9) Мини‑приложение (WebApp)
    •    Разделы: Каталог, Поиск/Фильтры, Корзина/Чекаут, Мои заказы/бронирования, Отзывы.
    •    Карточка товара: фото, описание, две цены, вариант/кол‑во, наличие, Купить.
    •    Карточка услуги: фото, описание, две цены, календарь слотов, Бронировать.
    •    Карточка аукциона (если активирован модуль): текущая цена, шаги, стоп‑цена, таймер.
    •    Языки: RU/EN/… (переключатель + автодетект по Telegram locale).
    •    Поддержка тёмной/светлой темы.

⸻

10) Безопасность и стабильность
    •    Мультитенантные ACL по business_id.
    •    Rate‑limiter Telegram (глобальный/пер‑чат), ретраи на FLOOD/Too Many Requests.
    •    Идempotency‑ключи для платежей/вебхуков.
    •    Транзакции при резерве и бронировании.
    •    Валидация входа, санитизация HTML.
    •    Логи/метрики/Sentry.

⸻

11) Настройка тарифов/оплат (простота)
    •    Мастер подключения тарифа бизнесом: выбор плана → платёж через ЮKassa (наш аккаунт самозанятого) → активация.
    •    Мастер для ЮKassa бизнеса: вставить ShopId/Secret → кнопка “Проверить”.
    •    Мастер CRM/1С: OAuth/ключ → “Проверить”.

⸻

12) Тексты и i18n

Хранить в /webapp/src/i18n/<lang>.json и в /bot/utils/text.py. Примеры ключей:
    •    cta.buy, cta.book, auction.stop_price_note, checkout.cash, checkout.card, notify.order_started, notify.order_completed, …

⸻

13) Сценарии “от и до” (важные)

13.1 Покупка товара (безнал, ЮKassa)
    1.    Клик “Купить” в посте → Mini App карточка → “Оформить” → создаём заказ + резерв → редирект на оплату ЮKassa.
    2.    Webhook success → paid + уменьшаем stock → уведомление менеджеру/покупателю → (опционально) чек через ККТ/1С → аналитика.

13.2 Покупка товара (наличные)
    1.    Выбор “Наличные” → заказ awaiting_cash + резерв (короче TTL) → уведомление менеджеру.
    2.    Менеджер подтверждает получение → paid + уменьшаем stock; если нет — отмена, возврат резерва.

13.3 Бронирование услуги
    1.    Клик “Бронировать” → выбор слота → заказ + резервация слота → оплата (или awaiting_cash).
    2.    Успех → слот booked+1, нотификации; отмена/экспирация → слот освобождаем.

13.4 Аукцион
    1.    Владелец запускает аукцион из карточки товара (старт/шаги/стоп/длительность/anti‑sniper).
    2.    Постит в чаты: есть +шаг, ♻️, ⏳, 📑, 🔔.
    3.    В ЛС владельца всегда есть “📤 Поделиться”.
    4.    При ставках — обновляем подписи с историей.
    5.    Достигли стоп‑цены или истекло время — финал, топ‑3, уведомления.

⸻

14) Ограничения тарифов (пример)
    •    Basic: 100 позиций, 1 менеджер, без CRM/1С/аукционов/розыгрышей.
    •    Plus: 1000 позиций, 5 менеджеров, ЮKassa, отзывы, расширенная аналитика.
    •    Pro: неограниченно, CRM + 1С, аукционы, розыгрыши, мульти‑менеджеры.

⸻

15) Переменные окружения

APP_ENV=prod
DATABASE_URL=postgres://…
REDIS_URL=redis://…
BOT_TOKEN=…
WEBAPP_URL=https://…
YOOKASSA_SHOP_ID=…        # для тарифов платформы (самозанятый)
YOOKASSA_SECRET_KEY=…
SENTRY_DSN=…

16) Проверки качества
    •    Юнит‑тесты: инвентарь/резерв/откаты, бронирование слотов, статусы платежей, аукцион anti‑sniper.
    •    Интеграционные: webhooks ЮKassa, CRM, ККТ/1С.
    •    Нагрузочные: постинг в крупные каналы, массовые ставки.

⸻

17) Что особенно важно помнить
    •    Аукцион — доп‑возможность. В обычных постах только “Купить” (товар) или “Бронировать” (услуга).
    •    В аукционном посте — специфичные кнопки (ставки/обновить/таймер/правила/уведомить).
    •    В ЛС владельца при аукционе — обязательно “📤 Поделиться”.
    •    Инвентарь: уменьшаем при оплате, возвращаем при отмене/экспирации.
    •    Две цены (нал/безнал) и выбор способа оплаты.
    •    Уведомления менеджеру при старте оформления и после завершения.
    •    Мультиязычие (3 языка) для всего интерфейса.
    •    14‑дневный Pro trial для бизнеса.
    •    Интеграции — максимально простая настройка.

⸻

18) Мини‑псевдокод (фрагменты)

Резерв товара:

@db.transaction
def create_order_and_reserve(business_id, user_id, items):
    for it in items:
        row = db.get_variant_for_update(it.variant_id, business_id)
        assert row.stock_qty >= it.qty, "Out of stock"
        db.insert_reservation(…expires_at=now+15min…)
    order_id = db.insert_order(status="awaiting_payment")
    return order_id
    
    Оплата ЮKassa (вебхук):
    
def yk_webhook(payload):
    pay = db.get_payment(payload.id)
    if payload.status == "succeeded":
        db.set_payment_paid(pay.id)
        db.commit_order(pay.order_id)  # списать резерв/слот, статус paid
        notify_manager("order_completed", …)
        
        Бронирование слота:
        
    @db.transaction
def book_slot(slot_id):
    slot = db.get_slot_for_update(slot_id)
    assert slot.booked < slot.capacity
    slot.booked += 1
    db.save(slot)
    
Аукцион (anti‑sniper, стоп‑цена):

def place_bid(auction_id, amount):
    auc = db.get_auction_for_update(auction_id)
    assert now < auc.ends_at and not auc.is_finished
    if amount >= auc.stop_price: auc.ends_at = now; auc.is_finished = True
    elif auc.ends_at - now < anti_sniper_window and not auc.anti_sniper_used:
        auc.ends_at += extend_seconds; auc.anti_sniper_used = True
    db.insert_bid(…)
    
Если чего‑то не хватает — добавляй, но не ломай ключевые принципы:
    •    в постинге товара одна кнопка “Купить”, услуги — “Бронировать”;
    •    кнопки обновления/таймера/ставок — только в аукционах;
    •    обязательная кнопка “📤 Поделиться” в ЛС владельца аукциона;
    •    две цены (нал/безнал) + выбор способа оплаты и корректная логика статусов;
    •    строгая мультитенантность БД;
    •    14‑дневный Pro trial;
    •    простые интеграции (ЮKassa/CRM/1С).

Это весь ТЗ/промт. Используй его как исходник для реализации и как чек‑лист на приёмке.
