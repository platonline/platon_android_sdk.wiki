Результат запроса - разные статусы оплаты в зависимости от отправленных параметров:
* **success** - успешный
* **error** - ошибка процесса оплаты
* **failure** - ошибка запроса

Регистрирует расписание для регулярных вторичных транзакций *SALE*  
Сделки создаются платежной платформой на основе данных, взятых из первичной транзакции
```java
public Call schedule(
    @NonNull final PlatonOrder platonOrder,
    @NonNull final PlatonRecurring platonRecurring,
    @NonNull final Integer periodDays,
    @NonNull final String hash,
    @Nullable final PlatonScheduleOptions platonScheduleOptions,
    @NonNull final PlatonScheduleCallback callback
)
```
<br/>
Отсроченный платеж для транзакции
Сделки создаются платежной платформой на основе данных, взятых из первичной транзакции

```java
public Call deschedule(
    @NonNull final PlatonRecurring platonRecurring,
    @NonNull final String hash,
    @NonNull final PlatonScheduleCallback callback
)
```