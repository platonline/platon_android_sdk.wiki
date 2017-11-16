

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