
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](../doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| apiKeyAuthCredentials | [`ApiKeyAuthCredentials`](auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |
| basicAuthCredentials | [`BasicAuthCredentials`](auth/basic-authentication.md) | The Credentials Setter for Basic Authentication |

The API client can be initialized as follows:

```java
import com.adyen.checkouttest.AdyenApIsClient;
import com.adyen.checkouttest.Environment;
import com.adyen.checkouttest.authentication.ApiKeyAuthModel;
import com.adyen.checkouttest.authentication.BasicAuthModel;
import com.adyen.checkouttest.exceptions.ApiException;
import com.adyen.checkouttest.http.response.ApiResponse;
import org.slf4j.event.Level;

public class Program {
    public static void main(String[] args) {
        AdyenApIsClient client = new AdyenApIsClient.Builder()
            .loggingConfig(builder -> builder
                    .level(Level.DEBUG)
                    .requestConfig(logConfigBuilder -> logConfigBuilder.body(true))
                    .responseConfig(logConfigBuilder -> logConfigBuilder.headers(true)))
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .apiKeyAuthCredentials(new ApiKeyAuthModel.Builder(
                    "X-API-Key"
                )
                .build())
            .basicAuthCredentials(new BasicAuthModel.Builder(
                    "Username",
                    "Password"
                )
                .build())
            .environment(Environment.PRODUCTION)
            .build();

    }
}
```

## Adyen APIsClient Class

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

### Apis

| Name | Description | Return Type |
|  --- | --- | --- |
| `getPaymentsApi()` | Provides access to Payments controller. | `PaymentsApi` |
| `getDonationsApi()` | Provides access to Donations controller. | `DonationsApi` |
| `getPaymentlinksApi()` | Provides access to Paymentlinks controller. | `PaymentlinksApi` |
| `getModificationsApi()` | Provides access to Modifications controller. | `ModificationsApi` |
| `getRecurringApi()` | Provides access to Recurring controller. | `RecurringApi` |
| `getOrdersApi()` | Provides access to Orders controller. | `OrdersApi` |
| `getUtilityApi()` | Provides access to Utility controller. | `UtilityApi` |
| `getAccountCompanylevelApi()` | Provides access to AccountCompanylevel controller. | `AccountCompanylevelApi` |
| `getAccountMerchantlevelApi()` | Provides access to AccountMerchantlevel controller. | `AccountMerchantlevelApi` |
| `getAccountStorelevelApi()` | Provides access to AccountStorelevel controller. | `AccountStorelevelApi` |
| `getPayoutsettingsMerchantlevelApi()` | Provides access to PayoutsettingsMerchantlevel controller. | `PayoutsettingsMerchantlevelApi` |
| `getUsersCompanylevelApi()` | Provides access to UsersCompanylevel controller. | `UsersCompanylevelApi` |
| `getUsersMerchantlevelApi()` | Provides access to UsersMerchantlevel controller. | `UsersMerchantlevelApi` |
| `getMyApIcredentialApi()` | Provides access to MyApIcredential controller. | `MyApIcredentialApi` |
| `getApIcredentialsCompanylevelApi()` | Provides access to ApIcredentialsCompanylevel controller. | `ApIcredentialsCompanylevelApi` |
| `getApIcredentialsMerchantlevelApi()` | Provides access to ApIcredentialsMerchantlevel controller. | `ApIcredentialsMerchantlevelApi` |
| `getApIkeyCompanylevelApi()` | Provides access to ApIkeyCompanylevel controller. | `ApIkeyCompanylevelApi` |
| `getApIkeyMerchantlevelApi()` | Provides access to ApIkeyMerchantlevel controller. | `ApIkeyMerchantlevelApi` |
| `getClientkeyCompanylevelApi()` | Provides access to ClientkeyCompanylevel controller. | `ClientkeyCompanylevelApi` |
| `getClientkeyMerchantlevelApi()` | Provides access to ClientkeyMerchantlevel controller. | `ClientkeyMerchantlevelApi` |
| `getAllowedoriginsCompanylevelApi()` | Provides access to AllowedoriginsCompanylevel controller. | `AllowedoriginsCompanylevelApi` |
| `getAllowedoriginsMerchantlevelApi()` | Provides access to AllowedoriginsMerchantlevel controller. | `AllowedoriginsMerchantlevelApi` |
| `getWebhooksCompanylevelApi()` | Provides access to WebhooksCompanylevel controller. | `WebhooksCompanylevelApi` |
| `getWebhooksMerchantlevelApi()` | Provides access to WebhooksMerchantlevel controller. | `WebhooksMerchantlevelApi` |
| `getPaymentmethodsMerchantlevelApi()` | Provides access to PaymentmethodsMerchantlevel controller. | `PaymentmethodsMerchantlevelApi` |
| `getTerminalsTerminallevelApi()` | Provides access to TerminalsTerminallevel controller. | `TerminalsTerminallevelApi` |
| `getTerminalactionsCompanylevelApi()` | Provides access to TerminalactionsCompanylevel controller. | `TerminalactionsCompanylevelApi` |
| `getTerminalactionsTerminallevelApi()` | Provides access to TerminalactionsTerminallevel controller. | `TerminalactionsTerminallevelApi` |
| `getTerminalordersCompanylevelApi()` | Provides access to TerminalordersCompanylevel controller. | `TerminalordersCompanylevelApi` |
| `getTerminalordersMerchantlevelApi()` | Provides access to TerminalordersMerchantlevel controller. | `TerminalordersMerchantlevelApi` |
| `getTerminalsettingsCompanylevelApi()` | Provides access to TerminalsettingsCompanylevel controller. | `TerminalsettingsCompanylevelApi` |
| `getTerminalsettingsMerchantlevelApi()` | Provides access to TerminalsettingsMerchantlevel controller. | `TerminalsettingsMerchantlevelApi` |
| `getTerminalsettingsStorelevelApi()` | Provides access to TerminalsettingsStorelevel controller. | `TerminalsettingsStorelevelApi` |
| `getTerminalsettingsTerminallevelApi()` | Provides access to TerminalsettingsTerminallevel controller. | `TerminalsettingsTerminallevelApi` |
| `getAndroidfilesCompanylevelApi()` | Provides access to AndroidfilesCompanylevel controller. | `AndroidfilesCompanylevelApi` |
| `getSplitconfigurationMerchantlevelApi()` | Provides access to SplitconfigurationMerchantlevel controller. | `SplitconfigurationMerchantlevelApi` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getLoggingConfig()` | Logging Configuration instance. | [`ReadonlyLoggingConfiguration`](../doc/api-logging-configuration.md) |
| `getApiKeyAuthCredentials()` | The credentials to use with ApiKeyAuth. | [`ApiKeyAuthCredentials`](auth/custom-header-signature.md) |
| `getBasicAuthCredentials()` | The credentials to use with BasicAuth. | [`BasicAuthCredentials`](auth/basic-authentication.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

