Добро пожаловать в WIKI Platon!

Описание инициализации СДК описано на странице [PlatonSDK](https://github.com/platonline/platon_android_sdk/wiki/PlatonSDK)

Для клиентов которые не поддерживают PCI DSS сертификацию сделаны следующие адаптеры:

* [PlatonWebSaleAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonWebSaleAdapter) - API-адаптер для создания транзакции захвата в платформе веб-платежей
* [PlatonWebOneClickSaleAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonWebOneClickSaleAdapter) - API-адаптер для процедур интеграции и использование протокола "Оплата в Один Клик" для продавцов электронной коммерции
* [PlatonWebScheduleAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonWebScheduleAdapter) - API-адаптер для создания подписки по графику в платформе веб-платежей.
Если учетная запись клиента поддерживает повторяющиеся операции, клиент будет получать специальные ссылки, чтобы запрос POST со специальными параметрами который должен быть отправлен для управления периодическими платежами на основе расписания
* [PlatonWebRecurringAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonWebRecurringAdapter) - API для облегчения платежей, обычно используемых для создания новых транзакций на основе уже сохраненной информации о держателях карт из предыдущих операций в платформе веб-платежей
PlatonRecurring платежи, используемые для создания новых транзакций на основе уже сохраненной информации владельца карты из предыдущих операций

Для клиентов, которые поддерживают PCI DSS сертификацию сделаны следующие адаптеры:

* [PlatonSaleAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonSaleAdapter) - API для облегчения захвата транзакций во время SMS и первого этапа DMS
* [PlatonCaptureAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonCaptureAdapter) - API-адаптер для облегчения захвата транзакций во время DMS
* [PlatonCreditVoidAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonCreditVoidAdapter) - API-адаптер для облегчения работы над восстановлением и реверсией фонда
* [PlatonTransactionAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonTransactionAdapter) - API-адаптер для облегчения извлечения данных транзакций
* [PlatonRecurringAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonRecurringAdapter) - API для облегчения платежей, обычно используемых для создания новых транзакций на основе уже сохраненной информации о держателях карт из предыдущих операций
* [PlatonScheduleAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonScheduleAdapter) - API-адаптер для облегчения платежей по графику (повторяющихся). Плательщик может сделать следующий вариант оплаты: регулярный с периодом между платежами, ограничить оплату указанной суммы (транзакции), может установить задержку, после которой первые и последующие платежи с заданным периодом

Дополнительные классы которые использует СДК описаны в [PlatonUtils](https://github.com/platonline/platon_android_sdk/wiki/PlatonUtils)
