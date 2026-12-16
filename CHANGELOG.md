## [2026-12-16]
### Changed
- **Детальная страница авто (`cars/used/views/vehicle/vehicle.php`):** для кредитных пунктов в дисклеймере и списке выгод добавлена приписка `(Оценивайте свои финансовые возможности и риски)`.

## [2026-12-14]
### Changed
- **Временная акция — выгода 10% на автомобили с пробегом (без модификации Go-слоя):**
  - `cars/used/vendor/YApp.Showroom.class.php`: добавлен хелпер `YAppShowroom::applyUsedSaleDiscount()` с константой-рубильником `USED_SALE_DISCOUNT_PERCENT = 10` (округление выгоды до сотен).
  - Карточки витрины, подборок, рекомендованных, избранного и сравнения (`cars/used/views/vehicles/*.php`, `local/templates/yugavto.expert.theme/include/item_vehicle.php`, `main.cars.compilations.new/template.php`): добавлен вывод бейджа `Выгода до X ₽`, зачёркнутой старой цены и новой цены с префиксом «от».
  - Детальная страница авто (`cars/used/views/vehicle.php`, `cars/used/views/vehicle/vehicle.php`): синхронизирован вывод цены (`от X ₽` и зачёркнутой старой) и блока «Выгода на авто» с дисклеймером программ автосалона (Трейд-ин, Кредит).

## [2026-12-10]
### Changed
- **Детальная страница авто в кабинете (`v2/vehicle.php`, `.default/vehicle.php`):** документ `?doc=4` переименован из «Соглашение на использование ПЭП» в «Агентский договор».

## [2026-12-09]
### Added
- **Соглашение ПЭП (`cabinet/pep/index.php`, `cabinet/registration/index.php`, `app.js`):** создана страница `/cabinet/pep/` с текстом Соглашения об использовании простой электронной подписи и динамической текущей датой в шапке; в форму регистрации добавлен обязательный чекбокс со ссылкой на `/cabinet/pep/` (`target="_blank"`); обработчик `role="enableSubmit"` в `app.js` доработан для проверки отметки всех чекбоксов и заполнения всех обязательных видимых полей.
- **Форма входа в личный кабинет (`cabinet/login/index.php`):** добавлена кнопка переключения видимости пароля («Показать пароль» / «Скрыть пароль»).

## [2026-12-04]
### Changed
- **Рефакторинг фронтенда Кабинета (`yugavto:cabinet`, шаблон `v2`):**
  - Создан изолированный шаблон `local/components/yugavto/cabinet/templates/v2/` с переключением в `cabinet/index.php` (и Git-тегом `backup/cabinet-before-refactor` для мгновенного отката на `.default`).
  - В `v2/style.css` и `v2/script.js` вынесены стили и JS-логика, устранено дублирование инициализации Swiper и конфликт глобальных `.swiper` классов, убраны инлайн `<script>` и `style="..."`.
  - В `v2/cars.php` и `v2/vehicle_history.php` исправлен баг с двойным `uniqid()` для ID графика и реализована инициализация Chartist через `data-*` атрибуты.
  - В `v2/result_modifier.php` подключён `vue.min.js`, а в `v2/verify.php` реализован реактивный Vue 3 виджет проверки статуса верификации через `CabinetAPI.call('checkVerificationStatus')`.

## [2026-12-03]
### Fixed
- **Подтверждение переоценки (`class.php`):** исправлен вызов `VehicleService::postOfferDecision($userGuid, $vin, $docGuid, $accept)` (передача 4 скалярных аргументов вместо массива `$payload`).
- **Модалки предложений по цене (`class.php`, `modals.php`, `vehicle_offers.php`):** исправлено зацикливание при запросе СМС-кода — статус шага `CABINET_OFFER_STATUS` передаётся в `modals.php`, а при `offer_code` открывается `cabinet-offer-confirm` вместо `cabinet-offer-0`.
- **Таймаут генерации документов 1С (`OneCClient.php`):** увеличен таймаут `socketTimeout`/`streamTimeout` до 15 секунд для эндпоинта `GenerateADocument`.
- **Генерация документов в кабинете (`OneCClient.php`, `VehicleService.php`, `class.php`):** добавлено сохранение текста ошибки 1С при HTTP 4xx (`getLastError()`) и маппинг в `prepareVehicleDocs()` («Отсутствует документ переоценка товаров, принятых на комиссию» для `doc=2` при `Не найден документ`, иначе «Не удалось сформировать документ в системе 1С.»).
- **Генерация документов в кабинете (`class.php`):** в `prepareVehicleDocs()` исправлен вызов несуществующего метода `generateDocument()` на `getDocument()`.
- **Список автомобилей в кабинете (`cars.php`):** исправлен вывод пробега (извлечение значения с `км` / `_general[7]` вместо `_general[1]`, где находится тип топлива) и добавлено разделение разрядов пробелом (`number_format`).
- **Верхнее меню кабинета (`.top_menu_cabinet.menu.php`):** ссылка пункта «Верификация» исправлена с `/cabinet/documents/` на `/cabinet/verify/`.

## [2026-12-02]
### Changed
- Переключение подключения виджетов v3 в  на Go API ().

# Changelog - yug-avto-expert.ru (Эксперт)

## [2026-12-04]
### Changed
- **Рефакторинг фронтенда Кабинета (`yugavto:cabinet`, шаблон `v2`):**
  - Создан изолированный шаблон `local/components/yugavto/cabinet/templates/v2/` с переключением в `cabinet/index.php` (и Git-тегом `backup/cabinet-before-refactor` для мгновенного отката на `.default`).
  - В `v2/style.css` и `v2/script.js` вынесены стили и JS-логика, устранено дублирование инициализации Swiper и конфликт глобальных `.swiper` классов, убраны инлайн `<script>` и `style="..."`.
  - В `v2/cars.php` и `v2/vehicle_history.php` исправлен баг с двойным `uniqid()` для ID графика и реализована инициализация Chartist через `data-*` атрибуты.
  - В `v2/result_modifier.php` подключён `vue.min.js`, а в `v2/verify.php` реализован реактивный Vue 3 виджет проверки статуса верификации через `CabinetAPI.call('checkVerificationStatus')`.

## [2026-12-03]
### Fixed
- **Подтверждение переоценки (`class.php`):** исправлен вызов `VehicleService::postOfferDecision($userGuid, $vin, $docGuid, $accept)` (передача 4 скалярных аргументов вместо массива `$payload`).
- **Модалки предложений по цене (`class.php`, `modals.php`, `vehicle_offers.php`):** исправлено зацикливание при запросе СМС-кода — статус шага `CABINET_OFFER_STATUS` передаётся в `modals.php`, а при `offer_code` открывается `cabinet-offer-confirm` вместо `cabinet-offer-0`.
- **Таймаут генерации документов 1С (`OneCClient.php`):** увеличен таймаут `socketTimeout`/`streamTimeout` до 15 секунд для эндпоинта `GenerateADocument`.
- **Генерация документов в кабинете (`OneCClient.php`, `VehicleService.php`, `class.php`):** добавлено сохранение текста ошибки 1С при HTTP 4xx (`getLastError()`) и маппинг в `prepareVehicleDocs()` («Отсутствует документ переоценка товаров, принятых на комиссию» для `doc=2` при `Не найден документ`, иначе «Не удалось сформировать документ в системе 1С.»).
- **Генерация документов в кабинете (`class.php`):** в `prepareVehicleDocs()` исправлен вызов несуществующего метода `generateDocument()` на `getDocument()`.
- **Список автомобилей в кабинете (`cars.php`):** исправлен вывод пробега (извлечение значения с `км` / `_general[7]` вместо `_general[1]`, где находится тип топлива) и добавлено разделение разрядов пробелом (`number_format`).
- **Верхнее меню кабинета (`.top_menu_cabinet.menu.php`):** ссылка пункта «Верификация» исправлена с `/cabinet/documents/` на `/cabinet/verify/`.

## [2026-12-02]
### Fixed
- **Карточки последних выкупленных авто (`services/buyout/index.php`):** исправлен вывод характеристик `_general` (извлечение `$i['value']` для ассоциативных массивов вместо прямого вывода `Array`, защита `array_chunk()` проверкой типа для PHP 8.x).

## [2026-12-04]
### Changed
- **Рефакторинг фронтенда Кабинета (`yugavto:cabinet`, шаблон `v2`):**
  - Создан изолированный шаблон `local/components/yugavto/cabinet/templates/v2/` с переключением в `cabinet/index.php` (и Git-тегом `backup/cabinet-before-refactor` для мгновенного отката на `.default`).
  - В `v2/style.css` и `v2/script.js` вынесены стили и JS-логика, устранено дублирование инициализации Swiper и конфликт глобальных `.swiper` классов, убраны инлайн `<script>` и `style="..."`.
  - В `v2/cars.php` и `v2/vehicle_history.php` исправлен баг с двойным `uniqid()` для ID графика и реализована инициализация Chartist через `data-*` атрибуты.
  - В `v2/result_modifier.php` подключён `vue.min.js`, а в `v2/verify.php` реализован реактивный Vue 3 виджет проверки статуса верификации через `CabinetAPI.call('checkVerificationStatus')`.

## [2026-12-03]
### Fixed
- **Подтверждение переоценки (`class.php`):** исправлен вызов `VehicleService::postOfferDecision($userGuid, $vin, $docGuid, $accept)` (передача 4 скалярных аргументов вместо массива `$payload`).
- **Модалки предложений по цене (`class.php`, `modals.php`, `vehicle_offers.php`):** исправлено зацикливание при запросе СМС-кода — статус шага `CABINET_OFFER_STATUS` передаётся в `modals.php`, а при `offer_code` открывается `cabinet-offer-confirm` вместо `cabinet-offer-0`.
- **Таймаут генерации документов 1С (`OneCClient.php`):** увеличен таймаут `socketTimeout`/`streamTimeout` до 15 секунд для эндпоинта `GenerateADocument`.
- **Генерация документов в кабинете (`OneCClient.php`, `VehicleService.php`, `class.php`):** добавлено сохранение текста ошибки 1С при HTTP 4xx (`getLastError()`) и маппинг в `prepareVehicleDocs()` («Отсутствует документ переоценка товаров, принятых на комиссию» для `doc=2` при `Не найден документ`, иначе «Не удалось сформировать документ в системе 1С.»).
- **Генерация документов в кабинете (`class.php`):** в `prepareVehicleDocs()` исправлен вызов несуществующего метода `generateDocument()` на `getDocument()`.
- **Список автомобилей в кабинете (`cars.php`):** исправлен вывод пробега (извлечение значения с `км` / `_general[7]` вместо `_general[1]`, где находится тип топлива) и добавлено разделение разрядов пробелом (`number_format`).
- **Верхнее меню кабинета (`.top_menu_cabinet.menu.php`):** ссылка пункта «Верификация» исправлена с `/cabinet/documents/` на `/cabinet/verify/`.

## [2026-12-02]
### Changed & Fixed
- **Проверка владения авто (`VehicleService::getMyCars()`):** заменён несуществующий эндпоинт `POST /MyCars` (`HTTP 404`) на `GET /User?GUID=...`, устраняя ложную ошибку 403 при переходе на детальную страницу автомобиля.
- **Перевод CIS-запросов на Go API (`class.php`, `cars.php`):**
  - В `prepareCars()` и `loadVehicleCisData()` запросы переведены с устаревшего PHP-эндпоинта на Go API (`/api/v1/cis/vehicles?type=used` и `/api/v1/cis/vehicle/{id}?type=used`).
  - Добавлена строгая сверка `vin` при разборе ответа Go API, исключающая подстановку чужого автомобиля при отсутствии VIN в каталоге витрины.
  - В `cars.php` добавлено fallback-отображение карточки автомобиля по данным 1С (VIN, цены, график), если авто ещё не выгружен в CIS.
- **Синхронизация сессии при верификации (`class.php`):** при подтверждении статуса в 1С обновляются ключи `$_SESSION['CABINET_USER_INFO']` и `$_SESSION['CABINET_USER_INFO_TIME']`, используемые в `header.php`, что устраняет повторный редирект на `/cabinet/verify/` в течение 5 минут.
- **Отправка форм (`Cabinet::sendform()`):** удалено прямое обращение к `protected` свойству `PHPMailer::$LE`, вызывавшее фатальную ошибку при отправке запроса на удаление аккаунта.

## [2026-12-01]
### Fixed
- **Валидация сложности пароля (`class.php`):** в `prepareProfile()` добавлена проверка наличия строчных и заглавных букв, цифр и спецсимволов (`!@#$%^&*`) при смене пароля.
- **Восстановление пароля (`Cabinet::passwdRecovery()`):** убрана блокировка по 60-секундному кулдауну `UF_CAB_LAST_SMS` на шаге отправки временного пароля после успешной проверки СМС-кода.
- **Смена пароля (`class.php`):** добавлен PRG-редирект `/cabinet/me/?passwd_changed=1#ok` после успешной смены пароля для гарантированного сброса хэша `#cabinet-me-passwd` и закрытия модального окна.
- **Уведомление при верификации (`verify.php`):** при подтверждении статуса в 1С выводится зелёное уведомление перед переходом в `/cabinet/`.
- **Проверка статуса верификации (`class.php`):** добавлен принудительный сброс Soft TTL кэша `OneCClient::clearCache()` перед запросом `getUserByGUID()` при ручной/AJAX проверке статуса и полное обновление `INFO` в сессии.
- **AJAX-экшены `yugavto:cabinet` (`class.php`):** добавлена инициализация `$GLOBALS['CABINET_USER']` (`ensureCabinetUserLoaded()`) в `checkVerificationStatusAction()`, `sendOfferSmsAction()` и `confirmOfferAction()`, устраняющая ошибку `Не найден идентификатор GUID пользователя` при AJAX-проверке верификации.
- **Модальное окно смены пароля (`modals.php`):** добавлено автоматическое закрытие `#cabinet-me-passwd` и очистка хэша URL после успешной смены пароля.
- **Авторизация 1С (`OneCClient::executeHttp()`):** добавлена передача Basic-авторизации (`$httpClient->setAuthorization()`) из `$this->config['api']`, устраняющая ошибку `401 Unauthorized` при всех запросах к 1С.
- **Ошибка регистрации (`Cabinet::regsterUser()`):** исправлено извлечение строкового `GUID` из ответа 1С (`['GUID' => '...']`), устраняющее `TypeError` при передаче массива в `AuthService::register(array $post, string $guid)`.

## [2026-11-30]
### Fixed
- **Таймаут 1С при регистрации (`OneCClient.php`):** увеличен таймаут сокета и потока до 10 секунд для мутирующих запросов (`POST`, `PATCH`, `PUT`, `DELETE`) при сохранении быстрого таймаута 2.5с для `GET`.
- **Восстановление пароля (`cabinet/recovery/index.php`):** добавлена проверка наличия пользователя в `b_user` и проверка результата `getSMSCodeByName()` с выводом понятного сообщения об ошибке вместо молчаливого перехода к вводу кода.

## [2026-11-20]
### Security & Hotfix
- **Устранение критических уязвимостей и аудит безопасности личного кабинета (`/cabinet/`):**
  - Удален открытый отладочный скрипт `cabinet/t.php` и заброшенный `local/php_interface/Cabinet/Cabinet2.php`.
  - Учетные данные 1С и SMS-шлюза вынесены в `local/php_interface/Cabinet/config.local.php` (добавлен в `.gitignore`), создан класс `Config.php`.
  - Во всех точках входа и формах кабинета (`registration`, `login`, `recovery`, `me`, `offers`) внедрена валидация `check_bitrix_sessid()`.
  - В `cabinet/recovery/index.php` устранена утечка одноразовых паролей в HTTP-поток ответа клиенту (удален `YApp::sp($new_passwd)`).
  - В `cabinet/vehicle/offers.php` ликвидирована BOLA / IDOR уязвимость (CWE-639) при согласовании уценки автомобиля: параметры `GUID` и `VIN` берутся из проверенной сессии авторизованного пользователя.
  - В `cabinet/vehicle/docs.php` добавлена валидация бинарного содержимого PDF перед отдачей заголовков в браузер.
  - Из `local/php_interface/YApp/BEESMS.class.php` удален паразитный UTF-8 BOM, приводивший к отправке заголовков и падению сессий Битрикса.

### Added & Changed
- **Реализация требований по кабинету комитента (w.txt):**
  - **Генерация QR-кода на `/cabinet/verify/`:** подключена штатная библиотека `/bitrix/js/main/qrcode/qrcode.min.js` с формированием QR-кода с полезной нагрузкой `{"GUID":"<GUID>"}`.
  - **Текстовые идентификаторы:** под QR-кодом размещен текстовый вывод номера телефона и GUID сессии для исключения ошибок сотрудников ДЦ при сверке.
  - **Ручная проверка статуса:** добавлена форма и кнопка запроса статуса верификации в 1С.
  - **Форма регистрации (`/cabinet/registration/`):** удалены поля «Серия» и «Номер» паспорта; внедрена предварительная проверка уникальности номера телефона в базе сайта до обращения в 1С для предотвращения создания дубликатов клиентов с новыми GUID.
  - **Доступ к профилю для неверифицированных клиентов (`/cabinet/me/`):** снята полная блокировка раздела («Раздел недоступен»); открыт доступ к просмотру своих данных, смене пароля и удалению аккаунта с выводом бейджа статуса верификации.
  - **Исправление сопоставления авто (`/cabinet/vehicle/main.php`):** поиск автомобиля в `MassAvto` переведен на сравнение по `VIN` вместо ошибочного хардкода `MassAvto[0]`.
  - **Устранение JS SyntaxError (`cabinet/index.php`, `cabinet/vehicle/history.php`):** инициализация Chartist изолирована в анонимные функции с безопасным префиксом `chart_md5(vin)`, устраняя сбой скриптов для VIN, начинающихся с цифры.

### Performance & Architecture
- **Фаза 5: Сквозное интеграционное тестирование, верификация требований w.txt и приемка:**
  - Разработан и успешно выполнен автоматизированный интеграционный тест-сьют (11 из 11 тестов пройдены со статусом PASSED):
    1. `1.1_duplicate_block`: подтверждена блокировка повторной регистрации номера ДО обращения в 1С.
    2. `1.2_clean_registration`: подтверждено создание чистых записей `b_user` (группа `CABINET_USERS` ID: 6, заполнение GUID) без паспортных данных.
    3. `2.1_guard_redirect`: подтвержден превентивный редирект неверифицированного клиента на `/cabinet/verify/`.
    4. `2.2_verify_page_content`: подтверждено наличие QR-кода `{"GUID":"..."}`, телефона, сессионного GUID и кнопки проверки в HTML-разметке.
    5. `2.3_me_unverified_access`: подтвержден доступ к профилю `/cabinet/me/` со статусным бейджем («Требуется верификация»).
    6. `3.1_change_passwd_guard`: подтверждена изоляция клиента на смене пароля при взведённом флаге `UF_CAB_CHANGE_PASSWD`.
    7. `3.2_password_update`: подтверждена смена пароля на безопасный (хэш bcrypt), сброс флага и успешная верификация `passwdVerify`.
    8. `4.1_sms_cooldown`: подтверждена блокировка повторной отправки SMS в течение 60 секунд.
    9. `4.2_bruteforce_protection`: подтверждена блокировка и аннулирование проверочного кода после 3 неверных попыток ввода.
    10. `5.1_bola_protection`: подтверждена блокировка несанкционированного доступа к чужому авто (`AccessDeniedException`).
    11. `5.2_circuit_breaker`: добавлен метод телеметрии `OneCClient::getCircuitBreakerStatus()` и подтвержден статус цепи.
  - Все тестовые пользователи и временные артефакты автоматически очищены из базы данных.
- **Фаза 4: Комплексный ЧПУ-компонент `yugavto:cabinet`, AJAX Action-контроллеры и оптимизация DOM:**
  - Разработан комплексный компонент `yugavto:cabinet` (`local/components/yugavto/cabinet/class.php`) с поддержкой режима SEF (ЧПУ маршрутизация для `cars`, `vehicle`, `vehicle_history`, `vehicle_offers`, `vehicle_docs`, `profile`, `verify`).
  - Реализован интерфейс `\Bitrix\Main\Engine\Contract\Controllerable` с нативными AJAX-контроллерами (`checkVerificationStatus`, `sendOfferSms`, `confirmOffer`) с автоматической префильтрацией `Authentication` и `Csrf`.
  - Внедрены защитные Guard-редиректы в `executeComponent()` до отправки HTTP-вывода:
    - Неавторизованные пользователи -> `/cabinet/login/`.
    - Неверифицированные пользователи при попытке доступа к автомобилям/оферам -> `/cabinet/verify/`.
    - Пользователи с требованием смены пароля (`UF_CAB_CHANGE_PASSWD`) -> `/cabinet/me/#cabinet-me-passwd`.
  - Разработаны шаблоны страниц в `local/components/yugavto/cabinet/templates/.default/` (`cars.php`, `vehicle.php`, `vehicle_history.php`, `vehicle_offers.php`, `profile.php`, `verify.php`).
  - Очищен подвал кабинета (`local/templates/yugavto.expert.cabinet/include/modals.php`): полностью удален паразитный цикл с 15 компонентами `bitrix:form.result.new` для общих форм сайта, сократив объем DOM и количество запросов к БД при открытии страниц кабинета.
  - Во все формы модальных окон кабинета внедрены CSRF-токены `bitrix_sessid_post()`.
  - В `urlrewrite.php` добавлено штатное правило для комплексного компонента `#^/cabinet/#`.
- **Фаза 3: Сервисный слой D7, Circuit Breaker и защита данных:**
  - Разработан HTTP-клиент `Cabinet\Client\OneCClient` на базе `Bitrix\Main\Web\HttpClient` с таймаутом сокета 2.5с.
  - Внедрен паттерн **Circuit Breaker** (порог 3 подряд сбоя, блокировка на 180с) с двухуровневым кэшированием (Soft TTL 10 мин, Hard TTL 24 ч), защищающий сайт от каскадных падений (504 Gateway Timeout) при сбоях 1С.
  - Разработан сервис автомобилей `Cabinet\Services\VehicleService` со строгой защитой от BOLA / IDOR (`assertVehicleOwnership`), гарантирующий проверку принадлежности авто до выдачи данных и выполнения переоценки.
  - Разработан сервис `Cabinet\Services\SmsService` с Rate Limiting (кулдаун 60 сек, блокировка кода после 3 неверных попыток ввода, криптостойкая генерация `random_int`, сверка `hash_equals`).
  - Разработан сервис `Cabinet\Services\AuthService` для работы со штатным ядром `b_user`.
  - В `local/php_interface/init.php` настроена автозагрузка классов пространства `Cabinet\` через `Loader::registerAutoLoadClasses()`.
  - Фасад `Cabinet.php` переведен на делегирование вызовов D7-сервисам с сохранением 100% обратной совместимости.
- **Фаза 2: Полный переход на штатную модель пользователей `b_user` и отказ от инфоблока 20:**
  - Полностью исключена зависимость от инфоблока №20: все операции регистрации, поиска, аутентификации, смены и восстановления паролей переведены на нативный API `CUser` / `\Bitrix\Main\UserTable` с привязкой к группе `CABINET_USERS` (ID: 6).
  - В сущность `USER` добавлены защитные UF-поля `UF_CAB_SMS_ATTEMPTS` (лимит 3 попытки ввода SMS-кода с автоблокировкой) и `UF_CAB_LAST_SMS` (принудительный кулдаун 60 секунд между отправками SMS).
  - В `Cabinet::passwdVerify` подключена штатная проверка хешей Битрикса через `\Bitrix\Main\Security\Password::equals` с поддержкой bcrypt.
  - Удалены устаревшие тестовые записи, среда подготовлена для чистой регистрации новых комитентов с нуля.
  - В `header.php` внедрено кэширование информации пользователя из 1С на 300 секунд в сессии с soft fallback при сбое 1С, устраняющее задержки сетевого waterfall.


## [2026-11-12]
### Changed
- **Унификация вывода SEO-текста в футере (`local/templates/yugavto.expert.theme/`):**
  - В `components/bitrix/news.detail/footer/template.php` блок `.footer-seo` переведён на `$APPLICATION->ShowViewContent('footer_seo')`.
  - В `components/bitrix/news.detail/footer/component_epilog.php` перенесена выборка `YApp::IBLOCK_SEO` (с кэшированием `/footer_seo_text` на 3600с) и fallback на `$GLOBALS['META']['meta']['seo_text']` / `seo_title`.
  - В `components/bitrix/news.detail/footer/result_modifier.php` оставлено только получение и кэширование `$arResult['BRANDS']` с защитой от пустых ответов.
  - В `footer.php` включено кэширование компонента футера (`CACHE_TYPE => "A"`).

## [2026-10-30]
### Fixed
- **Каталог авто с пробегом — карточки в блоке «Рекомендованные автомобили»:**
  - В файле `cars/used/views/vehicle.php` устранено ошибочное переопределение свойства `$item['_general'] = $item['general']`, приводившее к затиранию плоского массива строк вложенным массивом характеристик и выводу `Array • Array • Array` в шаблоне `recomended_vehicle.php`. Сохранен готовый плоский список строк `_general` из Go API с безопасным fallback.

## [2026-10-13]
### Fixed
- **Отказоустойчивость и защита от каскадных отказов при сбое yapps / Go API:**
  - В `local/php_interface/YApp/YApp.php`:
    - Переработан метод `YApp::httpGet`: число попыток сокращено до 1, таймаут соединения установлен в 1с (`CONNECTTIMEOUT = 1s`), общий таймаут — 2с (`TIMEOUT = 2s`).
    - Внедрен паттерн **Circuit Breaker (Fail-Fast)**: при сетевом сбое или 5xx ошибке хост блокируется на 30 секунд с мгновенной отдачей `false` за 0.0001с без ожидания сокетов.
    - Добавлен метод `YApp::safeJsonGet($url, $default = [])`.
  - Устранены блокирующие вызовы `file_get_contents` без таймаута с переводом на `YApp::safeJsonGet` и `YApp::httpGet`:
    - `local/templates/yugavto.expert.theme/components/bitrix/news.list/main.cards.cars/result_modifier.php` (счетчики автомобилей на главной)
    - `local/templates/yugavto.expert.theme/components/bitrix/news/pages/bitrix/news.detail/.default/result_modifier.php` (детальные страницы моделей)
    - `local/templates/yugavto.expert.theme/components/bitrix/news/pages/bitrix/news.list/.default/result_modifier.php` (каталог моделей)
    - `local/templates/yugavto.expert.theme/components/bitrix/news/offers.new/bitrix/news.detail/.default/result_modifier.php` (акции)
    - `local/templates/yugavto.expert.theme/components/bitrix/news/dealerships.new/bitrix/news.detail/.default/result_modifier.php` (страницы ДЦ)

## [2026-09-29]
### Fixed
- **Слайдер блока «Блог» на главной странице (`main.blog.new`):**
  - Устранено вертикальное смещение слайдов: для `.swiper-blog-on-main .swiper-slide` выравнивание `align-items: center` заменено на `stretch`.
  - Карточке `.blog-on-main-card` добавлены стили `width: 100%; height: 100%; display: flex; flex-direction: column;`, а в `template.php` добавлен класс `w-100`. Теперь карточки всегда выравниваются по единой верхней линии вне зависимости от количества строк в заголовке статьи.

## [2026-09-23]
### Security & SEO
- **Defense in Depth: нейтрализация клонов и фиксация канонических URL:**
  - В `local/php_interface/init.php` внедрена проверка заголовка `HTTP_HOST` по белому списку разрешенных доменов (`yug-avto-expert.ru`, `etest.yug-avto.ru`, `localhost`, `127.0.0.1`) с отдачей `403 Forbidden` неавторизованным хостам.
  - В `local/templates/yugavto.expert.theme/header.php` и `cars/used/index.php` ликвидирована небезопасная динамическая генерация канонических URL на базе `$_SERVER['HTTP_HOST']`. Домен жестко зафиксирован за `https://yug-avto-expert.ru`.
  - В микроразметке Schema.org Offer на детальной странице авто (`cars/used/index.php`) URL предложения привязан к основному домену сайта.
- **Размещение llms.txt:**
  - В корне сайта опубликован манифест `llms.txt` для взаимодействия с поисковыми и диалоговыми LLM-системами.

### Added
- **Адаптация плашки Cookie (`.cookie`) для мобильных устройств:**
  - Обновлены стили в `local/templates/yugavto.expert.theme/components/bitrix/news.detail/footer/style.css` по стандарту холдинга: установлены `min-height: 100px` (до 992px) и `min-height: 310px` (до 768px), исключающие перекрытие кнопки согласия фиксированными виджетами.
  - В шаблоне футера `footer/template.php` класс кнопки согласия заменен с `but-lg` на компактные паддинги `py-2 px-4`.
  - Сброшен кэш компонентов Битрикса и OPcache.

- **Возобновление работы раздела «Блог» (`/blog/`) и блока на главной:**
  - Снят принудительный редирект `LocalRedirect("/")` в `/blog/index.php`.
  - Раскомментирован и возвращен пункт «Блог» (`/blog/`) в выпадающее меню шапки раздела «О компании» (`/about/.top_menu_items.menu.php`).
  - Раскомментирован вызов компонента `bitrix:news.list` (`main.blog.new`) на главной странице сайта (`index.php`).
  - В списочном шаблоне главной (`main.blog.new`) и раздела блога (`blog.new`) добавлена проверка наличия изображения и оптимизированы теги `alt` и `title` через `YApp::getCleanAltText()`.
  - В детальный шаблон статей блога (`blog.new/bitrix/news.detail`) внедрена микроразметка Schema.org `NewsArticle` (`headline`, `image`, `datePublished`, `dateModified`, `publisher`, `articleBody`), добавлены безопасные атрибуты `alt` и `title` для изображений.
  - Сброшен кэш компонентов Битрикса, композитный кэш и OPcache.

## [2026-09-18]
### Removed
- **Удалена страница «Гарантия Юг-Авто Эксперт» (`/offers/garantiya-yug-avto-ekspert/`):**
  - Создана полная резервная копия удаленной страницы в архиве `_backup/garantiya-yug-avto-ekspert_backup_20260918_161231.tar.gz`.
  - Удалена директория `/offers/garantiya-yug-avto-ekspert/`.
  - Удален пункт меню «Гарантия Юг-Авто Эксперт» из подменю акций (`/offers/.top_menu_items.menu.php`).
  - Удалена запись из файла карты сайта `sitemap-files.xml`.

## [2026-09-14]
### Fixed
- **AJAX-обработчик каталога автомобилей с пробегом (`/cars/used/api/index.php`):**
  - Подключен легковесный пролог Битрикса (`prolog_before.php`) с отключением статистики и тяжелых проверок (`STOP_STATISTICS`, `NO_KEEP_STATISTIC`, `NO_AGENT_STATISTIC`, `NO_AGENT_CHECK`, `DisableEventsCheck`, `NOT_CHECK_PERMISSIONS`), аналогично витрине холдинга.
  - Метод получения данных переведен с небезопасного прямого `file_get_contents()` на `YAppShowroom::httpGet()` с разбором параметров пагинации и защитой от зависания по таймауту. Ошибки HTTP 500 при скролле и пагинации каталога авто с пробегом полностью ликвидированы.
- **Защита от сбоев в конфигурации каталога (`cars/used/vendor/Config.php`):**
  - В конфиге каталога обращение к домену API обёрнуто в безопасную конструкцию `(class_exists('YApp') ? YApp::GO_API_DOMAIN : 'apps.yug-avto.ru')`, исключающую Fatal Error при вызове без инициализированного ядра Битрикса.

## [2026-08-18]
### Changed
- Переведена структура `sitemap.xml` на плоский одноуровневый индекс: файлы `sitemap-brands.xml` и `sitemap-vehicles.xml` внедряются напрямую в `sitemap.xml` без промежуточного `sitemap-cis.xml`.
- Актуализированы директивы `Allow:` в `robots.txt` под плоскую структуру карт сайта.
- Создан файл `robots.txt` на DEV-окружении (`etest.yug-avto.ru`) с полным запретом на индексацию `Disallow: /`.

### Removed
- Удалены устаревшие неактуальные sitemap-файлы инфоблоков (`sitemap-iblock-13.xml`, `sitemap-iblock-18.xml`) и неиспользуемые XML/YML фиды (`used-vehicles.xml`, `used-vehicles.yml`, `sitemap-cis.xml`).

## [2026-08-17]
### Fixed
- Перенесена валидация ответа Go API, условий 404 и редиректов 301 до вызова `prolog_after.php` в `/cars/used/index.php`, заменен ранний вызов `header.php` на `prolog_before.php`.
- В `/cars/new/index.php` настроен мгновенный 301 редирект на `/cars/used/` до вызова `header.php`.
- Защищен цикл `foreach` в `/cars/used/views/vehicles.php` проверкой `is_array()` от падения при пустом результате каталога.
- Добавлена гарантированная инициализация D7 Culture в `init.php`.

## [2026-08-07]
### Added
- Внедрена автоматическая генерация файла `llms.txt` в корне сайта Эксперта в составе регулярного крона `cron/makeSitemap.php`.

### Changed
- Переведён вызов списка выкупленных автомобилей в `services/buyout/index.php` со старого эндпоинта PHP-монолита на современный высокопроизводительный эндпоинт Go API (v1) `/api/v1/cis/random` с лимитом `limit=12`.

### Fixed
- Удален неиспользуемый фильтр `dealership=1489` из компонента `main.cards.cars` (`result_modifier.php` и `script.js`).
- Убрана жесткая канонизация на корень в `services/buyout/index.php`. Теперь подстраницы выкупа (`/services/buyout/citroen/` и т.д.) имеют правильный self-canonical.

### Added
- Внедрена дефолтная авто-генерация тега `<link rel="canonical" href="...">` на самого себя (self-canonical) в `header.php` для всех статических страниц сайта с отсечением GET-параметров.

## [2026-08-04]
### Fixed
- Исправлена генерация URL в методе `makeFilterUrl` (`YApp.Showroom.class.php`):
  - При выборе одной модели формируется ЧПУ вида `/cars/used/avatr-11/` (или `/cars/used/avatr/avatr-11/`) без передачи параметров через GET.
  - Сохранён перенос модели в GET-параметр (`?model=avatr-11,avatr-12`) только при мультивыборе (2 и более моделей).

### Changed
- Внедрена нормализация и суммирование скидок на детальной странице авто (`cars/used/views/vehicle/vehicle.php`):
  - Приведение названий скидок к читаемым категориям («Трейд-ин», «Кредит», «Семейный автомобиль», «КАСКО в подарок», «Прямая скидка» и др.).
  - Автоматическое объединение скидок одного типа и суммирование их значений.

## [2026-08-03]
### Fixed
- Переключена витрина Эксперта (`cars/used/vendor/Config.php` и `YApp.Showroom.class.php`) с устаревшего PHP-монолита на Go API (`YApp::GO_API_DOMAIN`), что устранило 404 ошибку и привело алгоритм подмешивания CTA-карточек к единому стандарту с отступом `minGap = 12`.
- Исправлена пагинация витрины: при возврате на первую страницу ссылки теперь ведут в корень витрины без суффикса page-1/.
- Добавлен 301 редирект для URL, содержащих page-1, на соответствующий корневой адрес.

## [2026-08-03]
### Changed
- Модернизирована микроразметка Schema.org детальной страницы авто под стандарт JSON-LD (аналогично Авто.ру):
  - Переведено на единую сущность Product в формате JSON-LD с обогащенным описанием, массивом изображений, годом выпуска и карточкой продавца AutoDealer (ООО «Юг-Авто Эксперт»).
  - Из верстки (vehicle.php) полностью вычищены дублирующие HTML-атрибуты Microdata (itemscope, itemprop, itemtype).

## [2026-08-03]
### Deployed
- Успешный перенос пакета СЕО-доработок, микроразметки Schema.org/JSON-LD, 301-редиректов, заголовков Last-Modified и оптимизаций производительности на PROD-сервер (yug-avto-expert.ru).

## [2026-07-31]
### Added
- Оптимизация PageSpeed:
  - Внедрена ленивая (отложенная) загрузка сторонних виджетов (Calltouch, Talk-Me, widgets3-script) по первому пользовательскому действию для снижения Total Blocking Time (TBT).

### Changed
- Удален сторонний импорт шрифтов Google Fonts (`@import url(https://fonts.googleapis.com...)`) из `bootstrap.min.css` в шаблонах темы и промо Эксперта.
- Обновлено формирование атрибутов `alt` и `title` для изображений автомобилей:
  - В списочных карточках авто (каталог, избранное, сравнение, рекомендации) они теперь генерируются строго из наименования (Бренд + Модель) с добавлением индекса ракурса.
  - На детальной странице автомобиля они формируются на основе H1-заголовка, включающего бренд, модель, год выпуска и пробег.
- В `dealerships/index.php` добавлен вывод 404 страницы для обработки некорректных адресов дилерских центров.

### Fixed
- Исправлена синтаксическая ошибка при отсутствии куки `SELECTED_CITY` в `assets/js/app.js`: фоллбек `|| '[]'` вынесен внутрь `JSON.parse()`, что предотвращает выброс исключения `SyntaxError: "undefined" is not valid JSON` и блокировку инициализации `CONNECTOR.SELECTED_CITY` у новых пользователей.
- Устранено зависание/блокировка воркеров PHP-FPM при жесткой перезагрузке страницы выкупа (`/services/buyout/`): внешние вызовы API `file_get_contents` обёрнуты в кэширование Bitrix (`\Bitrix\Main\Data\Cache`) с таймаутом соединения 2 секунды.
- Переведены все небезопасные вызовы `file_get_contents()` для внешних REST API на метод `YApp::httpGet()` с cURL, повторными попытками и фиксированным таймаутом соединения.

## [2026-07-30]
### Added
- Внедрена сквозная микроразметка Schema.org для улучшения поисковой оптимизации (п. 10 ТЗ):
  - Хлебные крошки размечены по стандарту `BreadcrumbList` и `ListItem` (включая последнюю страницу).
  - Элементы верхнего и мобильного меню размечены как `SiteNavigationElement`, а шапка страницы как `WPHeader`.
  - Футер размечен как `WPFooter` с указанием `copyrightHolder` и `copyrightYear`.
  - На главной странице добавлена JSON-LD разметка `WebSite` (с потенциальным действием поиска `SearchAction`) и `AutoDealer`.
  - В детальный шаблон новостей внедрена микроразметка `NewsArticle` со свойствами `headline`, `image`, `datePublished`, `dateModified`, `publisher` и `articleBody`.
  - Список автомобилей в каталоге обернут в родительскую сущность `ItemList` с указанием `numberOfItems`.
  - Карточки объявлений приведены к формату `Product` с вложенным объектом `Offer` (раскомментированы и скорректированы `price`, `priceCurrency` и `availability`).
  - Детальная страница автомобиля приведена к стандарту `Product` со вложенным `Offer` для корректной индексации.

## [2026-07-29]
### Added
- Добавлен нетрекаемый конфигурационный файл `/local/php_interface/yapps_config.php` для локальной настройки доменов Go API на DEV и PROD серверах.
- В `.gitignore` добавлены правила исключения временных файлов настроек домена, логов и файлов ключей `.json`.
- В класс `YApp` добавлен недостающий вспомогательный метод `getCleanAltText()` для генерации alt-тегов изображений.

### Changed
- Класс `YApp` переведен на наследование от `YAppConfig` для автоматической подгрузки доменов без перезаписи при слиянии Git-веток.
- Настроен беспарольный пуш и деплой на GitHub по SSH напрямую с серверов разработки (`serverDEV`) и прод-сервера (`Holding`).

### Added
- Реализованы 301-редиректы с `index.php`, `index.html` и `index.htm` на главную страницу (`/`) и 301-редирект множественных слэшей в URL в `/local/php_interface/init.php` (п. 1 и п. 2 ТЗ).
- Добавлена отдача заголовков `Last-Modified` и `If-Modified-Since` (`304 Not Modified`) для статических страниц и разделов сайтов (п. 10 ТЗ).
- Внедрен глобальный тумблер `ENABLE_FRONTEND_OPTIMIZATION` в `init.php` с созданием и подключением минифицированных бандлов стилей `bundle.app.min.css` и скриптов `bundle.app.min.js`.
- Добавлены упреждающие `dns-prefetch` и `preconnect` для домена API `apps.yug-avto.ru` в `header.php` (п. 13 ТЗ).
- Обновлен генератор карты сайта `/cron/makeSitemap.php` на динамическое определение пути корня сайта (`$dd = dirname(__DIR__)`) и домена (`$domain`).
- Настроена отдельная страница `404Cis.php` для проданных авто с выводом кнопок перехода на главную витрину, бренд или бренд+модель на базе переданного из `cars/used/index.php` контекста фильтра.
- Добавлен метатег `canonical` со ссылкой на `https://etest.yug-avto.ru/services/buyout/` на странице услуги выкупа.
- Добавлена поддержка константы `YApp::SITE_DOMAIN` в методах класса `YAppShowroom` для возможности гибкого переопределения домена в GET-параметре `site` при запросах к API Cis (для подтягивания метатегов на DEV-серверах).

### Fixed
- Исправлен баг в карточках автомобилей на странице услуги выкупа `/services/buyout/`: обновлена верстка картинок (обернута в контейнеры для поддержки CSS zoom эффекта) и переписан JS-обработчик на переключение при движении мышки (`mousemove` + `touchmove`) с динамическим расчетом индекса картинок.
- Исправлена неполадка с неподгружением данных автосалона на детальной странице авто: переписан запрос на текущий хост `$_SERVER['HTTP_HOST']` вместо жесткого прод-домена, и добавлена очистка от BOM-символов (`\ufeff`) в ответе API перед парсингом `json_decode()`.
