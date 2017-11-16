Запрос используется для выполнения транзакций *REFUND* и *REVERSAL*
* *REVERSAL* - транзакция используется для отмены удержания средств на карточном счете, ранее разрешенных транзакцией *AUTH*
* *REFUND* - транзакция используется для возврата средств на карточный счет, ранее представленный транзакциями *SALE* или *CAPTURE*

Результат запроса - разные статусы оплаты в зависимости от отправленных параметров:
* **success** - успешный
* **error** - ошибка процесса оплаты
* **failure** - ошибка запроса
```java
public Call creditVoid(
    @NonNull final String transactionId,
    @Nullable final Float partialAmount,
    @NonNull final String hash,
    @NonNull final PlatonCreditVoidCallback callback
)
```