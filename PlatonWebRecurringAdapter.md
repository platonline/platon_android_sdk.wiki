Если учетная запись клиента поддерживает повторяющиеся операции, клиенту будет предоставлена специальная переменная *RECURRING_URL*, на которою должен быть отправлен запрос POST со специальными параметрами для получения прямых периодических платежей.

Результат запроса - URL запрос который содержит ссылку на страницу платежа

```java
public Call recurringSale(
    @NonNull final PlatonProductRecurring productRecurring,
    @NonNull final PlatonRecurringWeb recurring,
    @Nullable final PlatonWebOptions platonWebOptions,
    @NonNull final PlatonWebCallback callback
)
```