# CI
## автоматическая сборка
   Сборка проекта осуществляется сервисом travis интегрированным репозиторием github. Для конфигурации travis в корневой каталог добавлен файл [.travis.yml](https://github.com/websyncio/websync-idea/blob/master/.travis.yml). В локальной ветке сборка автоматически запускается при каждом push изменений, также запускается сборка при запросе pull request и сигнализирует о готовности к merge c master. B случае если сборка не проходит - pull request блокируется. о состоянии проекта сигнализирует "badge"
![](https://travis-ci.org/websyncio/websync-idea.svg?branch=master)
При клике на него происходит редирект на страницу travis с логами сборки проекта. Возможна настройка отсылки почты в случае проблем с билдом авторам комита или всей команде
[Более подробно документация travis](https://docs.travis-ci.com/user/tutorial/?utm_source=help-page&utm_medium=travisweb)
## определениe процента покрытия тестами
   Для определения процента покрытия кода тестами - отношение количества строк кода вызываемых тестами и куда тесты не заходят, используется плагин [jacoco](https://www.jacoco.org/jacoco/trunk/doc/) (java code coverage) Для этого необходимые dependency внесены в [build.gradle](https://github.com/websyncio/websync-idea/blob/master/build.gradle), для сохранения результатов работы плагина используется сервис [codecov](https://codecov.io/) интегрированный с github
badge ![](https://codecov.io/gh/websyncio/websync-idea/branch/master/graph/badge.svg)
*Эта проверка предоставляет только справочную информацию или она может заблокировать pull request?*
## запуск unit tectoв
UNIT tectы автоматически запускаются при автосборке [travis](https://docs.travis-ci.com/user/tutorial/?utm_source=help-page&utm_medium=travisweb). результаты прохождения тестов можно увидеть в консоли лога сборки, наличие хотябы одного упавшего теста переводит билд в состояние failed
## статический анализ кода
При клике на [Codacy quality badge](https://app.codacy.com/gh/websyncio/websync-idea/dashboard) происходит редирект на app.codacy.com на страницу анализа кода и сoстояния pull requests  если они есть

*Каким образом запускается проверка Codacy?*
*Эта проверка предоставляет только справочную информацию или она может заблокировать pull request?*