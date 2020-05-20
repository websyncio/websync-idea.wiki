# Формат сообщений
Обмен сообщений происходит посредсвом запросов и ответов. Не все запросы требуют ответов. <br/>

Все json-запросы должны содержать поле “type".<br/>

Пример запроса: 
```js
{
    “type”: ”update-component”,
    “data”: { <данные команды (могут отсутствовать)> }
}
```
А все json-ответы должны содержать поля “status" и “type", <br/>
“status”: 0 – okay, команда успешно принята и исполнена<br/>
“status”: не 0 – error, 1..255 - коды возможных ошибок.

Ответ: 
```js
{
    “type”: ”update-component-response”,
    “status”: 0
}
```

# Список команд
Реализовано:
* [get-modules](Messages-protocol#get-modules) (реализовано некорректно)
* [get-module](Messages-protocol#get-module) (реализовано некорректно)
* [update-component-instance](Messages-protocol#update-component-instance)
* [show-component](Messages-protocol#show-componentshow-page) <br/>
* [show-page](Messages-protocol#show-componentshow-page) <br/>

Не реализовано:
* [update-component](Messages-protocol#update-componentupdate-page)
* [update-page](Messages-protocol#update-componentupdate-page)

# Описания команд
## get-modules
Получить список имён всех модулей (первый запрос из pageeditor после подключения)<br/>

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
    “data”: ["module-name-0","module-name-1",...]
}
```

## get-module
Получить содержимое модуля по его имени<br/>

Запрос:<br/>
```js
{
    “command”: ”get-module”,
    “data“: “module-name“
}
```
Ответ:
```js
{
    “status”: 0..255,
    “data”: {
          < JSON - СТРУКТУРА, ОПИСЫВАЮЩАЯ ВСЕ JDI - ЭЛЕМЕНТЫ ВСЕХ КОМПОНЕНТОВ ВЫБРАННОГО МОДУЛЯ >
    }
}
```

## update-component-instance
В данном модуле <Имя модуля>
Обновить компонентный инстанс для страницы или компонента (команда на синхронизацию, после того как компонентный инстанс изменён), может быть использована в обе стороны: idea <-> pageeditor<br/>

Запрос:
```js
{
    “command”: ”update-component-instance”,
    “moduleName”: ”<Имя модуля>”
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

## update-component/update-page
Обновить компонент или страницу соответственно (команды на синхронизацию, после того как класс изменён), может быть использованы в обе стороны: idea <-> pageeditor<br/>

Запрос:
```js
{
    “command”: ”update-component/update-page”,
    “data”: {
         < JSON - СТРУКТУРА, ОПИСЫВАЮЩАЯ ВСЕ JDI - ЭЛЕМЕНТЫ КОМПОНЕНТА/СТРАНИЦЫ >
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

## show-component/show-page
Открыть компонент или страницу в pageeditor (команда посылается из idea через экшн «show in pageeditor»).<br/>
Отправить сообщение из pageeditor'а в хром-плагин с уведомлением о выборе файла, 
используется только в одну сторону: idea -> pageeditor<br/>

Запрос:
```js
{
    “command”: ”show-component/show-page”,
    “id”: “ < ID КОМПОНЕНТА > ”
}
```
Ответ (не обязательно):
```js
{
    “status”: 0..255
}
```

