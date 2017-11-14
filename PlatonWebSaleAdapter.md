
Операция используется для немедленных веб-платежей.  
Результат запроса - URL запрос который содержит ссылку на страницу оплаты
```java
public Call sale(
    @NonNull final List<PlatonProductSale> productSales,
    @NonNull final String successUrl,
    @Nullable final String orderId,
    @Nullable final PlatonPayerWebSale payerWebSale,
    @Nullable final PlatonWebSaleOptions webSaleOptions,
    @NonNull final PlatonWebCallback callback
)
```