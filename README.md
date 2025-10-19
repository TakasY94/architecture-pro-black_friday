## Как запустить 4ое задание
(Протестировано на Windows, команды выполнялись в git Bash, выполнять из root директории проекта)

#### Запускаем контейнеры
```bash
docker compose -f ./task4_sharding-repl-cache/compose.yaml up -d
```

#### Включаем конфигурационный сервер
```bash
docker exec -i configSrv mongosh --port 27017 <<EOF
rs.initiate({_id : "config_server", configsvr: true, members: [{ _id : 0, host : "configSrv:27017" }]});
EOF
```

#### Включаем shard1
```bash
docker exec -i shard1-1 mongosh --port 27018 <<EOF
rs.initiate({_id : "shard1RS",members: [{ _id : 0, host : "shard1-1:27018" }, { _id : 1, host : "shard1-2:27018" }, { _id : 2, host : "shard1-3:27018" }]});
EOF
```


#### Включаем shard2
```bash
docker exec -i shard2-1 mongosh --port 27019 <<EOF
rs.initiate({_id : "shard2RS",members: [{ _id : 0, host : "shard2-1:27019" }, { _id : 1, host : "shard2-2:27019" }, { _id : 2, host : "shard2-3:27019" }]});
EOF
```


#### Подключаем шарды
```bash
docker exec -i mongos_router mongosh --port 27020 <<EOF
sh.addShard( "shard1RS/shard1-1:27018");
sh.addShard( "shard2RS/shard2-1:27019");
sh.status();
EOF
```
```bash
docker exec -i mongos_router mongosh --port 27020 <<EOF
sh.enableSharding("somedb");
sh.shardCollection("somedb.helloDoc", { "name" : "hashed" } );
EOF
```

#### Заполняем тестовыми данными
```bash
docker exec -i mongos_router mongosh --port 27020 <<EOF
use somedb;
for(var i = 0; i < 1000; i++) {
db.helloDoc.insert({age:i, name:"ly"+i});
}
db.helloDoc.countDocuments();
EOF
```

#### Смотрим количество документов на первом шарде
```bash
docker exec -i shard1-1 mongosh --port 27018 <<EOF
use somedb;
db.helloDoc.countDocuments();
EOF
```

#### Смотрим количество документов на втором шарде
```bash
docker exec -i shard2-1 mongosh --port 27019 <<EOF
use somedb;
db.helloDoc.countDocuments();
EOF
```

#### Смотрим общий статус монго
```bash
docker exec -i mongos_router mongosh --port 27020 <<EOF
sh.status();
EOF
```

#### Проверяем уменьшение задержки посредством кэширование
```bash
curl -o /dev/null -s -w "Время 1го запроса: %{time_total} сек\n" "http://localhost:8080/somedb/users"
```

```bash
curl -o /dev/null -s -w "Время 2го запроса: %{time_total} сек\n" "http://localhost:8080/somedb/users"
```

## Итоговая схема задания 6 CDN
![Схема.png](Scheme.png)

[Схема.drawio](task6_CDN%2F5.drawio)


## Архитектурный документ для заданий 7-10 
[architecture_document_7-10.md](architecture_document_7-10.md)