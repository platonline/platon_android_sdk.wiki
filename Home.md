Добро пожаловать в WIKI Platon!

Описание инициализации СДК описано на странице [PlatonSDK](https://github.com/platonline/platon_android_sdk/wiki/PlatonSDK)

Для клиентов которые не поддерживают PCI DSS сертификацию сделаны следующие адаптеры:

* [PlatonWebSaleAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonWebSaleAdapter) - API-адаптер для создания транзакции захвата в платформе веб-платежей
* [PlatonWebOneClickSaleAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonWebOneClickSaleAdapter) - API-адаптер для процедур интеграции и использование протокола "Оплата в Один Клик" для продавцов электронной коммерции
* [PlatonWebScheduleAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonWebScheduleAdapter) - API-адаптер для создания подписки по графику в платформе веб-платежей.
Если учетная запись клиента поддерживает повторяющиеся операции, клиент будет получать специальные ссылки, чтобы запрос POST со специальными параметрами который должен быть отправлен для управления периодическими платежами на основе расписания
* [PlatonWebRecurringAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonWebRecurringAdapter) - API для облегчения платежей, обычно используемых для создания новых транзакций на основе уже сохраненной информации о держателях карт из предыдущих операций в платформе веб-платежей
PlatonRecurring платежи, используемые для создания новых транзакций на основе уже сохраненной информации владельца карты из предыдущих операций

Для клиентов, которые поддерживают PCI DSS сертификацию сделаны следующие адаптеры:

* [PlatonSaleAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonSaleAdapter) - API для облегчения захвата транзакций во время SMS и первого этапа DMS
* [PlatonCaptureAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonCaptureAdapter) - API-адаптер для облегчения захвата транзакций во время DMS
* [PlatonCreditVoidAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonCreditVoidAdapter) - API-адаптер для облегчения работы над восстановлением и реверсией фонда
* [PlatonTransactionAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonTransactionAdapter) - API-адаптер для облегчения извлечения данных транзакций
* [PlatonRecurringAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonRecurringAdapter) - API для облегчения платежей, обычно используемых для создания новых транзакций на основе уже сохраненной информации о держателях карт из предыдущих операций
* [PlatonScheduleAdapter](https://github.com/platonline/platon_android_sdk/wiki/PlatonScheduleAdapter) - API-адаптер для облегчения платежей по графику (повторяющихся). Плательщик может сделать следующий вариант оплаты: регулярный с периодом между платежами, ограничить оплату указанной суммы (транзакции), может установить задержку, после которой первые и последующие платежи с заданным периодом

## Интеграция Google Pay:

Показать кнопку google pay:
Вы можете настроить кнопку google pay с помощью xml:
```xml
<com.platon.sdk.widget.GooglePayButton     
android:id="@+id/google_pay_button"     
android:layout_width="match_parent"     
android:layout_height="wrap_content"     
android:layout_gravity="center"     
android:clickable="true"     
android:focusable="true"        
app:black="false"        
app:withText="true"         
app:shadow="true"/>
```
`app:black` – если `true` то кнопка будет черного цвета, если `false`, то кнопка будет белого цвета
`app:withText` – если `true`, то кнопка будет с текстом "Оплатить через"
`app:shadow` – если `true`, то кнопка будет с контуром (доступно только для белых кнопок)

Для пользования кнопкой google pay добавьте код:
```java
public class GooglePayActivity extends BaseActivity implements PlatonGooglePayCallback { 
	private GooglePayButton googlePayButton;
        private GooglePayHelper googlePayHelper;
@Override 
protected void onCreate(@Nullable Bundle savedInstanceState) {
 	super.onCreate(savedInstanceState);
 	setContentView(R.layout.activity_google_pay);
	googlePayButton = (GooglePayButton) findViewById(R.id.google_pay_button);
  	googlePayHelper = new GooglePayHelper();
 	googlePayHelper.initGooglePay(context, enviroment, new 	GooglePayReadyToPayListener() { 
 	   @Override 
	    public void showGooglePayButton(boolean isShow) { 
   	     if (isShow) {
  	           googlePayButton.setVisibility(View.VISIBLE);
  	           googlePayButton.setOnClickListener(new View.OnClickListener() {
  	               @Override 
         	       public void onClick(View v) { 
          	          googlePayButton.setEnabled(false);
            	          googlePayHelper.openGooglePay(activity, platonOrderGooglePay, platonPayerGooglePay, platonGooglePayOptions, this, auth);
   	              } 
  	          });
 	        } else { 
 	           googlePayButton.setVisibility(View.GONE);
 	        } 
	    } 
	});
```
`enviroment` – значение `GooglePayHelper.ENVIRONMENT_TEST` для теста, `GooglePayHelper.ENVIRONMENT_PRODUCTION` для прода.

Чтобы получить данные с GooglePayApp:
```java
@Override 
protected void onActivityResult(int requestCode, int resultCode, @Nullable Intent data) { 
    super.onActivityResult(requestCode, resultCode, data); 
    googlePayHelper.resultGooglePay(requestCode, resultCode, data);
     googlePayButton.setEnabled(true); 
}
```

PlatonGooglePayAdapter

Результат запроса - разные статусы оплаты в зависимости от отправленных параметров:
 `success` - успешный
 `decline` - отмененный
 `recurringInit` - успешный с рекуррентной оплатой
 `secure3d` - успешный с URL-запросом на странице 3D проверки
 `async` - успешный асинхронный
 `error` - ошибка процесса оплаты
 `failure` - ошибка запроса
Система единого сообщения(SMS). SMS представляет собой транзакцию SALE. Он используется для авторизации и записи одновременно. Эта операция обычно используется для немедленных платежей.
```java
public Call sale(
         @NonNull final PlatonOrderGooglePay order,
         @NonNull final String paymentToken,
         @Nullable final PlatonPayerGooglePay payerSale,
         @Nullable final PlatonGooglePayOptions platonSaleOptions, 
        @NonNull final PlatonGooglePayCallback platonGooglePayCallback 
)
```
Эта операция использовалась для хранения средств на платежной карточке. Другими словами, это первый шаг двух этапной транзакции. Средства списываются и удерживаются с кредитной карты клиента.  Обратите внимание, что деньги еще не переведены на расчетный счет. Это происходит при захвате кредитной карты.
```java
public Call auth(
        @NonNull final PlatonOrderGooglePay order,
        @NonNull final String paymentToken,
        @Nullable final PlatonPayerGooglePay payerSale,
        @Nullable final PlatonGooglePayOptions platonSaleOptions,
        @NonNull final PlatonGooglePayCallback platonGooglePayCallback 
)
```