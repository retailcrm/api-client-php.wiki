Для корректной работы фреймворка надо добавить подключения:

В файл lib\RetailCrm\ApiClient.php пропишите
require_once "/Http/Client.php";

В файл lib\RetailCrm\Http\Client.php пропишите
require_once "/../Response/ApiResponse.php";
