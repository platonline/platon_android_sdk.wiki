Результат запроса - разные статусы оплаты в зависимости от отправленных параметров:
* **success** - успешный
* **error** - ошибка процесса оплаты
* **failure** - ошибка запроса

Получает статус заказа из платформы платежей
```java
public Call getTransactionStatus(
    @NonNull final String transactionId,
    @NonNull final String hash,
    @NonNull final PlatonTransactionStatusCallback callback
)
```
<br/>

Получает всю историю транзакций по заказу
```java
public Call getTransactionDetails(
    @NonNull @Size(max = TEXT) final String transactionId,
    @NonNull final String hash,
    @NonNull final PlatonTransactionDetailsCallback callback
)
```