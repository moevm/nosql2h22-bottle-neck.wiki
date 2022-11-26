## REST requests

### Как работать на сервере

Использовать функцию `user_request`: первым аргументом передать `MongoClient`, вторым аргументом передать функцию для выполнения. Функция для выполнена имеет следующую сигнатуру:
* Принимает один аргумент `session_id: str` -- id пользователя
* Возвращает `flask.Response` (обычно делается через `flask.make_response()`)

Как преобразовывать точки из реальных координат в точку на картинке:
* Получить параметры: `min_x, min_y, x_coeff, y_coeff = get_scale_parameters(users_db, session_id)`
* Точка имеет формат `(x, y)`. Преобразование следующие: `((x - min_x) * x_coeff, (y - min_y) * y_coeff)`
* Обратное преобразование: `(x / x_coeff + min_x, y / y_coeff + min_y)`

### Запросы

1. GET \map_image
```json
{
}
```
*Уже реализовано*

2. GET \roads
```json
{
"min": Int
"max": Int
"address": String
"type": String
}
```
*Нужно вызывать соответсвующую функцию и возвращать результат*

3. GET \ways
```json
{
"minTime": Double
"maxTime": Double
"minLength": Double
"maxLength": Double
}
```
*Нужно вызывать соответсвующую функцию и возвращать результат*

4. POST \simulate
```json
{
"point1": { 
"x": Int,
"y": Int
}
"point2": { 
"x": Int,
"y": Int
}
"radius": Float
"carCount": Int 
}
```
На сервере: *сгенерировать polygon, выбрать дороги (функция уже есть), передать параметры функцию `simulate`, записать данные в БД (для дорог уже есть функция, для маршрутов будет написана), обновить картинку (если отрисовка на сервере)*
На клиенте: *POST запрос, GET запрос на дороги и маршруты, GET запрос на картинку (если отрисовка на сервере)*

5. DELETE \clear

На сервере: *вызвать функцию для удаления данных, обновить картинку (если отрисовка на сервере)*
На клиенте: *DELETE запрос, GET запрос на картинку (если отрисовка на сервере)*

## Mongo Requests

1. Добавление маршрутов:
```python
db.routes.insertOne({
    "user": session_id,
    "date": datetime.utcnow(),
    "length": route_len1,
    "time": route_time1,
    "points": [
        [lon1, lat1],
        [lon2, lat2],
        [lon3, lat3]
    ],
    "workloads": [
        workload1,
        workload2
    ]
})
```

Сейчас маршрут генерируется случайно, все поля заполнены, кроме `user` и `date`. Надо заполнить поля `user` и `date` и записать в БД.

2. Запрос дорог:
```python
db.roads.find({
    "user": session_id,
    "workload": {
        "$lte": max_workload,
        "$gte": min_worklaod
    },
    "address": {
        "$regex": address_part
    },
    "type": road_type
})
```

3. Запрос маршрутов:
```python
db.routes.find({
    "user": session_id,
    "length": {
        "$lte": max_len,
        "$gte": min_len
    },
    "time": {
        "$lte": max_route_time,
        "$gte": min_route_tim
    }
})
```

4. Удаление текущих данных:
```python
db.roads.updateMany(
    {
        "user": session_id,
        "worload": {
            "$exists": True
        }
    },
    {
        "$unset": {
            "workload"
        }
    }
)
db.routes.deleteMany({
    "user": session_id
})
```
5. Обновление времени документов:
```
db.routes.updateMany(
    {
        "user": session_id
    },
    {
        "date": datetime.utcnow()
    }
)
db.roads.updateMany(
    {
        "user": session_id
    },
    {
        "date": datetime.utcnow()
    }
)
db.roads.updateOne(
    {
        "_id": session_id
    },
    {
        "date": datetime.utcnow()
    }
)
```