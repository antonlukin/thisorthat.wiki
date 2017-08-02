= /comments =
//Работа с комментарями//

== GET /comments/show ==
//Запросить комментарии к вопросам//

**Запрос:**
{{{
GET /comments/show/[:item_id]
}}}

**Авторизация:**
{{{
Для этого метода авторизация необязательна. 
}}}

**Параметры запроса:**
{{{
[:item_id] — id вопроса 
}}}

**Ответ сервера:**
{{{
Array
(
    [:comment_id] => Array
        (
            [item] => %i
            [user] => %i
            [text] => %s
            [parent] => %i
        )

     [:comment_id] => Array
        (
            [item] => %i
            [user] => %i
            [text] => %s
            [parent] => %i
        )
)
}}}

**Примеры запросов:**
{{{
curl -i -X GET "https://thisorthat.ru/api/comments/show/2"
}}}

\\ 

== POST /comments/add ==
//Добавить новый комментарий//

**Запрос:**
{{{
POST /comments/add/
}}}

**Авторизация:**
{{{
Для этого метода требуется авторизация.
}}}

**Параметры запроса:**
{{{
параметров нет
}}}

**POST данные:**
{{{
:comments — структура с новыми вопросами:
Array
(
     Array
     (
          [item] => %s,
          [text] => %s,
          [parent] => %i
     ),
     Array
     (
          [item] => %s,
          [text] => %s,
          [parent] => %i
     )
)

item — id вопроса, к которому добавляется комментарий
text — текст комментария. Максимальная длина — 1000 символов
parent — необязательный параметр. id родительского комментария. По умолчанию 0
}}}

**Ответ сервера:**
{{{
Array
(
    [comments] => Array
    (
        %i, 
        %i
    )
)
}}}

**Примеры запросов:**
{{{
curl -i -H "Authorization: Basic MTg6YjUwMDdkYzczMjliNjBkZTBmZjM4MGMxMjZiNGZjNTI=" -d '{"comments":[{"item":"2","text":"Мой комментарий"}]}' -X POST  https://thisorthat.ru/api/comments/add/
}}}


[[API|← Вернуться к описанию]]