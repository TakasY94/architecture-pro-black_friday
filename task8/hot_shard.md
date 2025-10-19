# Горячие шарды

## Описание проблемы
Из-за категории «Электроника» произошла перегрузка одного из шардов MongoDB, так как 70% запросов приходилось именно на эти товары. 

## Метрики 
Производительность

* CPU Usage: >80% (db.serverStatus().cpu).
* Memory Usage: >90% (db.serverStatus().mem).
* Network Traffic: Разница >30% (db.serverStatus().network).
* Disk I/O: (db.serverStatus().metrics.commands).

Количество документов для каждого шарда
```bash
docker exec -i shard1-1 mongosh --port 27018 <<EOF
use somedb;
db.helloDoc.countDocuments();
EOF
```

Задержки выполнения операций
```bash
db.serverStatus().opLatencies;
```

## Методы устранения горячих шардов
sh.startBalancer(); // Включает балансировщик
sh.getBalancerState(); // Проверяет статус (true — включен)

Ручная миграция тяжёлого чанка
```bash
sh.moveChunk("db.products", { category: "Электроника" }, "shard2-1");
```

Поменять шард-ключ

Если текущий не обеспечивает равномерного распределения данных, то можно использовать хэшированный шард-кдюч
```bash
sh.shardCollection("somedb.products", { _id: "hashed" })
```

Zoned sharding
```bash
sh.addShardToZone("shard01", "zoneA");
sh.addShardToZone("shard02", "zoneB");

sh.updateZoneKeyRange(
  "shop.products",
  { category: "Электроника", _id: ObjectId("000000000000000000000000") },
  { category: "Электроника", _id: ObjectId("800000000000000000000000") },
  "zoneA"
);
sh.updateZoneKeyRange(
  "shop.products",
  { category: "Электроника", _id: ObjectId("800000000000000000000000") },
  { category: "Электроника", _id: ObjectId("ffffffffffffffffffffffff") },
  "zoneB"
);
```
