# Формат сообщений
Обмен сообщений происходит посредством запросов и ответов. Не все запросы требуют ответов. <br/>

Все json-запросы должны содержать поле “type".<br/>

Пример запроса: 
```js
{
    “type”: ”do-something”,
    “data”: { <данные команды (могут отсутствовать)> }
}
```
А все json-ответы должны содержать поля “status" и “type", <br/>
“status”: 0 – okay, команда успешно принята и исполнена<br/>
“status”: не 0 – error, 1..255 - коды возможных ошибок<br/>
В случае ошибки в сообщение должен быть добавлен атрибут:<br/>
“error”: ” <ТЕКСТ ОПИСЫВАЮЩИЙ ПРИЧИНУ ОШИБКИ> ”


Ответ: 
```js
{
    “type”: ”do-something-response”,
    “status”: 0..255
    “error”: ” <ТЕКСТ ОПИСЫВАЮЩИЙ ПРИЧИНУ ОШИБКИ, если status не 0> ”
}
```

# Список команд
* [get-modules](Messages-protocol#get-modules)
* [get-module](Messages-protocol#get-module)
* [update-component-instance](Messages-protocol#update-component-instance)
* [show-component](Messages-protocol#show-componentshow-pageshow-site) <br/>
* [show-page](Messages-protocol#show-componentshow-pageshow-site) <br/>
* [show-site](Messages-protocol#show-componentshow-pageshow-site) <br/>
* [update-component](Messages-protocol#update-componentupdate-pageupdate-site)
* [update-page](Messages-protocol#update-componentupdate-pageupdate-site)
* [update-site](Messages-protocol#update-componentupdate-pageupdate-site)

# Описания команд
## get-modules
Получить список имён всех модулей (первый запрос из pageeditor после подключения)<br/>

Запрос:<br/>
```js
{
    “type”: ”get-modules”
}
```
Ответ:
```js
{
    “type”: ”get-modules-response”
    “status”: 0..255,
    “data”: ["module-name-0","module-name-1",...]
}
```

## get-module
Получить содержимое модуля по его имени<br/>

Запрос:<br/>
```js
{
    “type”: ”get-module”,
    “moduleName“: “<Имя модуля>“
}
```
Ответ:
```js
{
    “type”: ”get-module-response”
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
    “type”: ”update-component-instance”,
    “moduleName”: ”<Имя модуля>”
    “data”: {
         < JSON - СТРУКТУРА, ОПИСЫВАЮЩАЯ ВСЕ ЭЛЕМЕНТЫ КОМПОНЕНТНОГО ИНСТАНСА(тип, названия поля, аттрибуты) >
    }
}
```
Ответ:
```js
{
    “type”: ”update-component-instance-response”,
    “status ”: 0..255,
    “error”: ” < ТЕКСТ ОПИСЫВАЮЩИЙ ПРИЧИНУ ОТКАЗА В ОБНОВЛЕНИИ > ”
}
```

## update-component/update-page/update-site
Обновить компонент, страницу, сайт соответственно (команды на синхронизацию, после того как класс изменён), может быть использованы в обе стороны: idea <-> pageeditor<br/>

Запрос:
```js
{
    “type”: ”update-component/update-page/update-site”,
    “data”: {
         < JSON - СТРУКТУРА, ОПИСЫВАЮЩАЯ ВСЕ JDI - ЭЛЕМЕНТЫ КОМПОНЕНТА/СТРАНИЦЫ/САЙТА >
    }
}
```
Ответ:
```js
{
    “type”: ”update-component-response/update-page-response/update-site-response”,
    “status ”: 0..255,
    “error”: ” < ТЕКСТ ОПИСЫВАЮЩИЙ ПРИЧИНУ ОТКАЗА В ОБНОВЛЕНИИ > ”
}
```

## show-component/show-page/show-site
Открыть компонент, страницу, сайт соответственно в pageeditor (команда посылается из idea через экшн «Show In Page Editor»).<br/>
Отправить сообщение из pageeditor'а в хром-плагин с уведомлением о выборе файла, 
используется только в одну сторону: idea -> pageeditor<br/>

Запрос:
```js
{
    “type”: ”show-component/show-page/show-site”,
    “className”: “ < ПОЛНОЕ ИМЯ КЛАССА КОМПОНЕНТА > ”
}
```
Ответ (не обязательно):
```js
{
    “type”: ”show-component-response/show-page-response/show-site-response”,
    “status”: 0..255,
    “error”: ” < ТЕКСТ ОПИСЫВАЮЩИЙ ПРИЧИНУ ОТКАЗА > ”
}
```

