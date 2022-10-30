**http://{url}/api/post/filter**

GET запрос

принимает параметры ввиде

?name=""&distance=0&distance_type=2&count=0&page=1&count_type=2&page=2

- page - страница тип число
- name - Название тип строка
- distance- Название тип число
- distance_type- Название тип число
- count- Название тип число
- count_type- Название тип число

в ответ запроса приходить объект с отфильтрованнЫми данными и пагинация
{
  data: [],
  pagination: {
    "currentPage": 1,
    "totalPages": 1,
    "totalItems": 0,
    "itemsInPages": 5
  }
}