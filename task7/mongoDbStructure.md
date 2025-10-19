# Задание 7

## Таблица orders 
```json
{
  "_id": ObjectId, // Уникальный идентификатор заказа
  "customerId": ObjectId, // Идентификатор клиента (ссылка на коллекцию users)
  "orderDate": ISODate, // Дата и время оформления заказа
  "items": [ // Список заказанных товаров
    {
      "productId": ObjectId, // Идентификатор товара (ссылка на коллекцию products)
      "quantity": Number, // Количество единиц товара
      "price": Number // Цена за единицу товара на момент заказа
    }
  ],
  "status": String, // Статус заказа (например, "pending", "processing", "shipped", "delivered", "cancelled")
  "totalAmount": Number, // Общая сумма заказа
  "geoZone": String // Геозона заказа (например, "EU", "US", "ASIA")
}
```
Потенциальные кандидаты для shard keys

customerId: Идентификатор клиента, часто используется в запросах (например, для получения истории заказов пользователя).
geoZone: Геозона заказа, если заказы группируются по регионам.
orderDate: Дата и время заказа, но это монотоно возрастающее поле, что может привести к проблемам с балансировкой.
_id: Уникальный идентификатор, но без семантики, подходит для хэширования.

Выбранная стратегия шардирования

Shard key: { customerId: "hashed" } (хэшированный ключ на основе customerId).
Стратегия: Hashed sharding (хэшированное шардирование), где данные распределяются равномерно по шардам на основе хэша customerId.

## Таблица products  
```json
{
  "_id": ObjectId, // Уникальный идентификатор товара
  "name": String, // Наименование товара
  "category": String, // Категория товара (например, "smartphones", "accessories", "appliances")
  "price": Number, // Цена товара
  "stockByGeoZone": [ // Остаток товара в каждой геозоне
    {
      "geoZone": String, // Геозона (например, "EKAT", "KALININGRAD")
      "stock": Number // Количество товара в наличии
    }
  ],
  "attributes": { // Дополнительные атрибуты
    "color": String, // Цвет товара
    "size": String // Размер товара (если применимо)
  }
}
```
Потенциальные кандидаты для shard keys

category: Категория товара, если товары группируются по типам (например, "smartphones").
_id: Уникальный идентификатор товара.
name: Название, но низкая кардинальность для дубликатов.

Выбранная стратегия шардирования

Shard key: { _id: "hashed" } 
Стратегия: Hashed sharding, равномерное распределение

## Таблица carts  
```json
{
  "_id": ObjectId, // Уникальный идентификатор корзины
  "userId": ObjectId, // Идентификатор пользователя (null для гостевых корзин)
  "sessionId": String, // Идентификатор сессии для гостей (null для пользовательских корзин)
  "items": [ // Список товаров в корзине
    {
      "productId": ObjectId, // Идентификатор товара (ссылка на коллекцию products)
      "quantity": Number // Количество единиц товара
    }
  ],
  "status": String, // Статус корзины ("active", "ordered", "abandoned")
  "createdAt": ISODate, // Дата и время создания корзины
  "updatedAt": ISODate, // Дата и время последнего обновления корзины
  "expiresAt": ISODate // Время удаления корзины (TTL для автоматической очистки)
}
```
Потенциальные кандидаты для shard keys

userId: Идентификатор пользователя, для пользовательских корзин.
sessionId: Идентификатор сессии, для гостевых корзин.
status: Статус, но низкая кардинальность ("active", "ordered", "abandoned").
createdAt: Дата создания, но монотоно возрастающее.

Выбранная стратегия шардирования

Shard key: { userId: "hashed" } (хэшированный ключ на основе userId; для гостевых корзин использовать sessionId как альтернативу или вычисляемое поле).
Стратегия: Hashed sharding

## Подключение шардирование
use somedb

sh.enableSharding("somedb")
sh.shardCollection("somedb.orders",   { "customerId": "hashed" })
sh.shardCollection("somedb.products", { "_id": "hashed" })
sh.shardCollection("somedb.carts",    { "user_id": "hashed" })