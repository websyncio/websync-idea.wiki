# Формат сообщений
Обмен сообщений происходит посредсвом запросов и ответов. Не все запросы требуют ответов. <br/>

Все json-запросы должны содержать поле “command".<br/>

Пример запроса: 
```js
{
    “command”: ”open-component”,
    “data”: ”данные команды (могут отсутствовать)”
}
```
А все json-ответы содержать поле “status", <br/>
“status”: 0 – okay<br/>
“status”: не 0 – error, 1..255-коды возможных ошибок.

Ответ: 
```js
{
    “status”: 0..255
}
```

# Список команд
Реализовано:
* [get-modules](Messages-protocol#get-modules)
* [update-component-instance](Messages-protocol#update-component-instance)
* [select-file](Messages-protocol#select-file) <br/>

Не реализовано:
* [get-component](Messages-protocol#get-component)
* [update-component](Messages-protocol#update-component)
* [open-component](Messages-protocol#open-component)

# Описания команд
## get-modules
Получить всё содержимое всех модулей в idea (первый запрос из pageeditor после подключения)<br/>

Запрос:<br/>
```js
{
    “command”: ”get-modules”
}
```
Ответ:
```js
{
    “status”: 0..255,
    “data”: {
         < JSON - СТРУКТУРА, ОПИСЫВАЮЩАЯ ВСЕ JDI - ЭЛЕМЕНТЫ ВСЕХ КОМПОНЕНТОВ ВСЕХ МОДУЛЕЙ >
    }
}
```

## update-component-instance
Обновить компонентный инстанс для страницы или компонента (команда на синхронизацию, после того как компонентный инстанс изменён), может быть использована в обе стороны: idea <-> pageeditor<br/>

Запрос:
```js
{
    “command”: ”update-component-instance”,
    “data”: {
         < JSON - СТРУКТУРА, ОПИСЫВАЮЩАЯ ВСЕ ЭЛЕМЕНТЫ КОМПОНЕНТНОГО ИНСТАНСА(тип, названия поля, аттрибуты) >
    }
}
```
Ответ:
```js
{
    “status ”: 0..255,
    “error”: ” < ТЕКСТ ОПИСЫВАЮЩИЙ ПРИЧИНУ ОТКАЗА В ОБНОВЛЕНИИ > ”
}
```
## update-component-instance
Обновить компонентный инстанс для страницы или компонента (команда на синхронизацию, после того как компонентный инстанс изменён), может быть использована в обе стороны: idea <-> pageeditor<br/>

Запрос:
```js
{
    “command”: ”update-component-instance”,
    “data”: {
         < JSON - СТРУКТУРА, ОПИСЫВАЮЩАЯ ВСЕ ЭЛЕМЕНТЫ КОМПОНЕНТНОГО ИНСТАНСА(тип, названия поля, аттрибуты) >
    }
}
```
Ответ:
```js
{
    “status ”: 0..255,
    “error”: ” < ТЕКСТ ОПИСЫВАЮЩИЙ ПРИЧИНУ ОТКАЗА В ОБНОВЛЕНИИ > ”
}
```

## select-file
Отправить сообщение из pageeditor'а в хром-плагин с уведомлением о выборе файла, 
используется только в одну сторону: idea -> pageeditor<br/>

Запроc:
```js
{
    “command”: ”select-file”,
    “data”: “< НАЗВАНИЕ ФАЙЛА >”
}
```

## update-component
Обновить компонент или страницу (команда на синхронизацию, после того как компонент изменён), может быть использована в обе стороны: idea <-> pageeditor<br/>

Запрос:
```js
{
    “command”: ”update-component”,
    “data”: {
         < JSON - СТРУКТУРА, ОПИСЫВАЮЩАЯ ВСЕ JDI - ЭЛЕМЕНТЫ КОМПОНЕНТА >
    }
}
```
Ответ:
```js
{
    “status ”: ”true / false”,
    “error”: ” < ТЕКСТ ОПИСЫВАЮЩИЙ ПРИЧИНУ ОТКАЗА В ОБНОВЛЕНИИ > ”
}
```

## open-component
Открыть компонент или страницу в pageeditor (команда посылается из idea через экшн «open in pageeditor»)<br/>

Запрос:
```js
{
    “command”: ”open-component”,
    “id”: “ < ID КОМПОНЕНТА > ”
}
```
Ответ:
```js
{
    “status”: 0..255
}
```

