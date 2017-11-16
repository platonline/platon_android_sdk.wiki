Система двойных сообщений (DMS) - DMS представлена транзакциями *AUTH* и *CAPTURE*.  
Используется для отправки ранее разрешенной транзакции(созданной с помощью запроса *AUTH*).  
Удержание средств будет переведено на счет мерчанта.

Результат запроса - разные статусы оплаты в зависимости от отправленных параметров:
* **success** - успешный
* **decline** - отмененный
* **error** - ошибка процесса оплаты
* **failure** - ошибка запроса
```java
public Call capture(
    @NonNull final String transactionId,
    @NonNull final String hash,
    @Nullable final Float partialAmount,
    @NonNull final PlatonCaptureCallback callback
)
```