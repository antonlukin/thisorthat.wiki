= /abuse =
//Работа с жалобами//

== POST /abuse/add ==
//Добавить жалобу на вопрос//

**Запрос:**
{{{
POST /abuse/add/
}}}

**Авторизация:**
{{{
Для этого метода требуется авторизация.
}}}

**POST данные:**
{{{
:abuse — структура с жалобами вида:
Array
(
     [:item] => 'typo',
     [:item] => 'censorship',
     [:item] => 'clone'
),
ключ :item — id вопроса
}}}

Варианты жалоб:
* //typo// - **В вопросе опечатка**
* //censorship// - **Неприемлемый вопрос**
* //clone// - **Этот вопрос уже был**

**Ответ сервера:**
{{{
Array
(
    [status] => %i,
    [description] => %s
)
}}}

**Примеры запросов:**
{{{
curl -i -H "Authorization: Basic MTg6YjUwMDdkYzczMjliNjBkZTBmZjM4MGMxMjZiNGZjNTI=" -d '{"abuse":{"2":"clone"}}' -X POST  https://thisorthat.ru/api/abuse/add/
}}}

\\ 

[[API|← Вернуться к описанию]]