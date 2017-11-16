Используйте этот инициализатор для создания объекта PlatonCredentials и используйте его для инициализации СДК. 
* **com.platon.sdk.CLIENT_KEY** - Уникальный ключ для идентификации учетной записи в платежной платформе. 
* **com.platon.sdk.CLIENT_PASS** - Пароль для аутентификации клиента в платежной платформе. 
* **com.platon.sdk.PAYMENT_URL** - URL-адрес для запроса платежной платформы. 
* **com.platon.sdk.TERM_URL_3DS** - URL-адрес, по которому клиент должен быть возвращен после 3DSecure проверки. Это поле обязательно, если ваша учетная запись поддерживает 3DSecure
````java
public static void init(
    @NonNull final String clientKey,
    @NonNull final String clientPass,
    @NonNull final String paymentUrl,

    @Nullable final String termUrl3Ds
)
````