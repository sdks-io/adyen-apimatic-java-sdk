
# Custom Header Signature



Documentation for accessing and setting credentials for ApiKeyAuth.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| X-API-Key | `String` | - | `xApiKey` | `getXApiKey()` |



**Note:** Auth credentials can be set using `apiKeyAuthCredentials` in the client builder and accessed through `getApiKeyAuthCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```java
import com.adyen.checkouttest.AdyenApIsClient;
import com.adyen.checkouttest.authentication.ApiKeyAuthModel;

public class Program {
    public static void main(String[] args) {
        AdyenApIsClient client = new AdyenApIsClient.Builder()
            .apiKeyAuthCredentials(new ApiKeyAuthModel.Builder(
                    "X-API-Key"
                )
                .build())
            .build();
    }
}
```


