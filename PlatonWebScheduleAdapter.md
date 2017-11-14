Периодические платежи по расписанию позволяют регулярно осуществлять платежи с сохраненными данными держателей карт.  
Результат запроса - URL запрос который содержит ссылку на страницу платежа
```java
public Call schedule(
    @NonNull final PlatonProduct platonProduct,
    @NonNull final PlatonRecurringWeb recurring,
    @NonNull final PlatonScheduleWebOptions scheduleOptions,
    @NonNull final PlatonWebCallback callback
)
```


Чтобы удалить существующее повторяющееся расписание, отправьте запрос POST с указанными ниже параметрами.  
Результат запроса - URL запрос который содержит ссылку на страницу платежа
```java
public Call deschedule(
    @NonNull final PlatonRecurringWeb recurring,
    @NonNull final PlatonWebCallback callback
)
```
