Система единого сообщения(SMS). SMS представляет собой транзакцию SALE. Он используется для авторизации и записи одновременно. Эта операция обычно используется для немедленных платежей.

Результат запроса - разные статусы оплаты в зависимости от отправленных параметров:
* **success** - успешный
* **unsuccess** - не успешный
* **recurringInit** - успешный с рекуррентной оплатой
* **secure3d** - успешный с URL-запросом на странице 3D проверки
* **async** - успешный ассинхронный
* **failure** - ошибка процесса оплаты
```java
public Call sale(
    @NonNull final PlatonOrderSale order,
    @NonNull final PlatonCard platonCard,
    @NonNull final PlatonPayerSale payerSale,
    @Nullable final PlatonSaleOptions platonSaleOptions,
    @NonNull final PlatonSaleCallback platonSaleCallback,
    @NonNull @PlatonOption final String auth
)
```