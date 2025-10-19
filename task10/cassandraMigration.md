# Миграция на Cassandra

## 10.1 Выбор критически важных сущностей
* Заказы (orders) - Быстрорастущее число заказов при большой нагрузке, скорость создания заказа не должна увеличиваться из-за загрузки
* Товары (products) - Количество товаров особо меняться не будет, но будет быстро меняться остаток товаров. Должен быть как можно более актуальным, чтобы избежать овербукинга
* Корзины (carts) - Частые обновления, без них невозможно будет создать заказ
* История заказов - Консистентность может чуть запаздывать при пиковых нагрузках, но не сильно иначе клиенты будут писать в техподдержку и отменять заказы
* Пользовательские сессии - Большая скорость новых записей в пиковые нагрузки

В cassandra переносим Заказы, Корзины, Истории заказов, Сессии

### Заказы (orders)
* Описание: Хранит активные заказы (status: "pending", "processing", "shipped"). Высокая частота записи (создание/обновление статусов) и чтения (проверка статуса, деталей перед оплатой).
* Partition Key: Композитный: geoZone (string, регион заказа, например, "EU", "US", "ASIA") + customerId (ObjectId как string, идентификатор клиента).
* Clustering Keys: orderDate (timestamp, descending для сортировки от новых к старым) + _id (для уникальности).
```sql
CREATE TABLE orders (
    geoZone text,
    customerId text,
    orderDate timestamp,
    _id text,
    items list<frozen<item>>,
    status text,
    totalAmount decimal,
    PRIMARY KEY ((geoZone, customerId), orderDate, _id)
) WITH CLUSTERING ORDER BY (orderDate DESC);
```
* Обоснование:
  * Равномерное распределение: geoZone распределяет заказы по регионам, а customerId обеспечивает уникальность внутри региона. Это минимизирует горячие партиции, так как даже активные пользователи (high-frequency buyers) распределяются по миллионам ключей.
  * Эффективный доступ: Запросы вроде "получить заказы пользователя в регионе" (SELECT * FROM orders WHERE geoZone = 'EU' AND customerId = '123') выполняются в одной партиции. Сортировка по orderDate DESC оптимизирует запросы на последние заказы.
  * Минимизация влияния решардинга: Cassandra использует vnodes, что делает добавление узлов лёгким — только часть токенов перемещается, а не полные партиции. Композитный ключ geoZone + customerId обеспечивает, что новые узлы равномерно получают данные, без необходимости полной реорганизации.
  * Риск горячих партиций: Возможен при экстремальной активности в одной geoZone ("US" во время акции). Однако customerId дробит данные внутри зоны, а геораспределённая репликация балансирует нагрузку между дата-центрами.


### История заказов (Order History)

* Описание: Хранит завершённые заказы (status: "delivered", "cancelled") для аналитики и пользовательских запросов (просмотр истории). Меньше write операций, больше read (аналитика, отчёты).
* Partition Key: Композитный: geoZone (string) + customerId (ObjectId как string).
* Clustering Keys: completedAt (timestamp, descending, дата завершения заказа) + _id.

```sql
CREATE TABLE order_history (
    geoZone text,
    customerId text,
    completedAt timestamp,
    _id text,
    orderDate timestamp,
    items list<frozen<item>>,
    status text,
    totalAmount decimal,
    PRIMARY KEY ((geoZone, customerId), completedAt, _id)
) WITH CLUSTERING ORDER BY (completedAt DESC);
```
* Обоснование:
  * Равномерное распределение: Как и в orders, geoZone + customerId обеспечивает балансировку по регионам и пользователям. Исторические данные накапливаются равномерно, так как завершённые заказы распределяются по времени и пользователям.
  * Эффективный доступ: Запросы вроде "история заказов пользователя в EU за месяц" (SELECT * FROM order_history WHERE geoZone = 'RU' AND customerId = '123' AND completedAt >= '2023-11-22') читают одну партицию с range scan по completedAt.
  * Минимизация влияния решардинга: Vnodes обеспечивают плавное перераспределение при добавлении узлов. Данные истории не обновляются (нет updates), что снижает overhead при масштабировании.
  * Риск горячих партиций: Низкий, так как writes редки (только при завершении заказа), а reads распределяются по времени (completedAt) и пользователям. Геораспределённость минимизирует региональные пики.

### Корзины (Carts)
* Описание: Временные данные активных корзин (status: "active", "ordered", "abandoned"). Высокая частота writes (добавление/удаление товаров) и reads (просмотр корзины).
* Partition Key: userId (ObjectId как string для авторизованных, или sessionId для гостей).
* Clustering Keys: createdAt (timestamp, descending) + _id (ObjectId как string).

```sql
CREATE TABLE carts (
    userId text,  -- or sessionId for guests
    createdAt timestamp,
    _id text,
    items list<frozen<map<text, int>>>,
    status text,
    updatedAt timestamp,
    expiresAt timestamp,
    PRIMARY KEY (userId, createdAt, _id)
) WITH CLUSTERING ORDER BY (createdAt DESC)
  AND default_time_to_live = 172800;  -- TTL 2 day
```

* Обоснование:
  * Равномерное распределение: userId/sessionId уникальны для каждой сессии, распределяя миллионы корзин по кластеру. Это предотвращает горячие партиции, так как даже активные пользователи создают ограниченное число корзин.
  * Эффективный доступ: Запросы вроде "активная корзина пользователя" (SELECT * FROM carts WHERE userId = '123' LIMIT 1) читают последнюю запись в партиции (оптимизировано через createdAt DESC).
  * Минимизация влияния решардинга: Временные данные (TTL = 2 дня) означают, что старые корзины автоматически удаляются, снижая объём данных при масштабировании. Vnodes обеспечивают равномерное добавление узлов.
  * Риск горячих партиций: Низкий, так как корзины short-lived, а userId/sessionId уникальны. Даже при пиковых нагрузках (50k users) нагрузка распределяется по миллионам ключей.

### Пользовательские сессии (User Sessions)

* Описание: Хранит данные сессий (гостевых или авторизованных), связывая sessionId/userId с корзинами. Временные, с TTL для очистки.
* Partition Key: sessionId (string для гостей, или userId для авторизованных).
* Clustering Keys: createdAt (timestamp, descending) + _id.
```sql
CREATE TABLE user_sessions (
    sessionId text,  -- or userId
    createdAt timestamp,
    _id text,
    cartId text,
    status text,
    expiresAt timestamp,
    PRIMARY KEY (sessionId, createdAt, _id)
) WITH CLUSTERING ORDER BY (createdAt DESC)
  AND default_time_to_live = 172800;  -- TTL 2 day
```
* Обоснование:
  * Равномерное распределение: sessionId/userId уникальны, распределяя сессии по кластеру.
  * Эффективный доступ: Запросы вроде "активная сессия пользователя" (SELECT * FROM user_sessions WHERE sessionId = 'abc123' LIMIT 1) читают последнюю сессию в партиции.
  * Минимизация влияния решардинга: Временные данные с TTL минимизируют объём при добавлении узлов. Vnodes распределяют новые сессии равномерно.
  * Риск горячих партиций: Минимален, так как сессии создаются per user/session, а TTL (2 дня) ограничивает накопление данных. Пиковые нагрузки распределяются по множеству ключей.

## 10.3 Стратегии обеспечения целостности данных
Выбор стратегий по сущностям

### Orders (и история заказов): 
  * Hinted Handoff
  * Read Repair (для orders)
  * Anti-Entropy (запланировано для истории заказов, где чтение происходит не так часто).

  Orders требуют высокой гарантии консистентности, чтобы избежать потерь прибыли. Hinted Handoff минимизирует задержку записи (критично в пике), Read Repair обеспечивает консистентность при чтении (status check), Anti-Entropy — для long-term integrity без overhead в реал-тайм.

### Products:
  * Hinted Handoff + Read Repair (primary)
  * Anti-Entropy (раз в неделю). 

Остатки - постоянные изменения, Hinted Handoff обеспечивает быстрое восстановление при падениях ноды.

Каталог - частое чтение, Read Repair позволяет сохранять консистентность, минимизируя overselling.

Anti-Entropy сильно бьёт по производительности чтения, так что можно проводить редко(Раз в неделю).


### Carts (и сессии):
  * Hinted Handoff + Anti-Entropy.

Временные данные, не требуют строгой консистентности в онлайне. Hinted Handoff для быстрого восстановления в случае падения ноды