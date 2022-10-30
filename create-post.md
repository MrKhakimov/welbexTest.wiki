**http://{domen}/api/post**

пост запрос

Загаловки для запроса

Content-Type: application/json

Тела запроса 

{
    "name": "welbex",
    "distance": 45,
    "count": 20
}

- поле name -- тип строка
- поле distance -- тип число
- поле count -- тип число

ответ получаем созданный объект

{
   id: 1,
   name: "welbex",
   distance: 45,
   count: 20
}