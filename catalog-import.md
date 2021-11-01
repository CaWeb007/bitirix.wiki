если вручную просто, то
положить файлы в папку /upload/1c_catalog/
запустить под админом урл сайта
/bitrix/admin/1c_exchange.php?type=catalog&mode=import&filename=import.xml
и обновлять страницу пока не получите success - импорт звершен
и так каждый файл
Если возникает ошибка (failure Ошибка проверки источника запроса. Обновите модуль обмена.)
то нужно выполнить в командной PHP-строке код:
COption::SetOptionString("catalog", "DEFAULT_SKIP_SOURCE_CHECK", "Y" );
COption::SetOptionString("sale", "secure_1c_exchange", "N" );