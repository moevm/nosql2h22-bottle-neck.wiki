1. GET \map_image
```json
{
}
```
2. GET \roads
```json
{
"min": Int
"max": Int
"address": String
"type": String
}
```
3. GET \ways
```json
{
"minTime": Double
"maxTime": Double
"minLength": Double
"maxLength": Double
}
```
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
//нужны координаты точек которые поставили
потом все запросы по get
5. DELETE \clear //Должно очиститься ВСЁ. чистим БД
потом заново запрашиваем image чистый. 
