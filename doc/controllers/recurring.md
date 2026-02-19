# Recurring

```java
RecurringApi recurringApi = client.getRecurringApi();
```

## Class Name

`RecurringApi`

## Methods

* [Post-Forward](../../doc/controllers/recurring.md#post-forward)
* [Get-Stored Payment Methods](../../doc/controllers/recurring.md#get-stored-payment-methods)
* [Post-Stored Payment Methods](../../doc/controllers/recurring.md#post-stored-payment-methods)
* [Delete-Stored Payment Methods-Stored Payment Method Id](../../doc/controllers/recurring.md#delete-stored-payment-methods-stored-payment-method-id)


# Post-Forward

Forwards the payment details you stored with Adyen to a third-party that you specify and returns the response from the third-party. Supports forwarding stored card details or [network tokens](https://docs.adyen.com/online-payments/network-tokenization). For more information, see [Forward stored payment details](https://docs.adyen.com/online-payments/tokenization/forward-payment-details).

```java
CompletableFuture<ApiResponse<CheckoutForwardResponse>> postForwardAsync(
    final String idempotencyKey,
    final CheckoutForwardRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idempotencyKey` | `String` | Header, Optional | A unique identifier for the message with a maximum of 64 characters (we recommend a UUID). |
| `body` | [`CheckoutForwardRequest`](../../doc/models/checkout-forward-request.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CheckoutForwardResponse`](../../doc/models/checkout-forward-response.md).

## Example Usage

```java
CheckoutForwardRequest body = new CheckoutForwardRequest.Builder(
    "http://thirdparty.example.com",
    "YOUR_MERCHANT_ACCOUNT",
    new CheckoutOutgoingForwardRequest2.Builder(
        "{\"amount\":{\"value\":100,\"currency\":\"USD\"},\"paymentMethod\":{\"creditCard\":{\"holderName\":\"{{holderName}}\",\"number\":\"{{number}}\",\"expiryMonth\":\"{{expiryMonth}}\",\"expiryYear\":\"{{expiryYear}}\"}}}",
        HttpMethod.POST
    )
    .credentials("YOUR_CREDENTIALS_FOR_THE_THIRD_PARTY")
    .headers(new LinkedHashMap<String, String>() {{
            put("Authorization", "Basic {{credentials}}");
        }})
    .urlSuffix("/payments")
    .build(),
    "YOUR_SHOPPER_REFERENCE"
)
.storedPaymentMethodId("M5N7TQ4TG5PFWR50")
.build();

recurringApi.postForwardAsync(null, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "storedPaymentMethodId": "M5N7TQ4TG5PFWR50",
  "pspReference": "XB7XNCQ8HXSKGK82",
  "response": {
    "status": 200,
    "headers": {
      "thirdparty-version": "2023-10-16"
    },
    "body": "{\"success\": \"ok\",\"data\": {\"tokenizeCreditCard\": {\"paymentMethod\": {\"id\": \"PAYMENT_METHOD_ID\"}}}}"
  }
}
```


# Get-Stored Payment Methods

Lists the tokens for stored payment details for the shopper identified in the path, if there are any available. The token ID can be used with payment requests for the shopper's payment. A summary of the stored details is included.

```java
CompletableFuture<ApiResponse<ListStoredPaymentMethodsResponse>> getStoredPaymentMethodsAsync(
    final String shopperReference,
    final String merchantAccount)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `shopperReference` | `String` | Query, Optional | Your reference to uniquely identify this shopper, for example user ID or account ID. Minimum length: 3 characters.<br><br>> Your reference must not include personally identifiable information (PII), for example name or email address. |
| `merchantAccount` | `String` | Query, Optional | Your merchant account. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListStoredPaymentMethodsResponse`](../../doc/models/list-stored-payment-methods-response.md).

## Example Usage

```java
recurringApi.getStoredPaymentMethodsAsync(null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "merchantAccount": "YOUR_MERCHANT_ACCOUNT",
  "shopperReference": "YOUR_SHOPPER_REFERENCE",
  "storedPaymentMethods": [
    {
      "brand": "visa",
      "expiryMonth": "10",
      "expiryYear": "30",
      "holderName": "John Smith",
      "id": "7219687191761347",
      "issuerName": "ISSUER_NAME",
      "lastFour": "1111",
      "name": "VISA",
      "shopperEmail": "john.smith@example.com",
      "shopperReference": "YOUR_SHOPPER_REFERENCE",
      "supportedRecurringProcessingModels": [
        "CardOnFile",
        "Subscription",
        "UnscheduledCardOnFile"
      ],
      "type": "scheme"
    }
  ]
}
```


# Post-Stored Payment Methods

Creates a token to store the shopper's payment details. This token can be used for the shopper's future payments.

```java
CompletableFuture<ApiResponse<StoredPaymentMethodResource>> postStoredPaymentMethodsAsync(
    final String idempotencyKey,
    final StoredPaymentMethodRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idempotencyKey` | `String` | Header, Optional | A unique identifier for the message with a maximum of 64 characters (we recommend a UUID). |
| `body` | [`StoredPaymentMethodRequest`](../../doc/models/stored-payment-method-request.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`StoredPaymentMethodResource`](../../doc/models/stored-payment-method-resource.md).

## Example Usage

```java
StoredPaymentMethodRequest body = new StoredPaymentMethodRequest.Builder(
    "YOUR_MERCHANT_ACCOUNT",
    new PaymentMethodToStore1.Builder()
        .encryptedCardNumber("test_4111111111111111")
        .encryptedExpiryMonth("test_03")
        .encryptedExpiryYear("test_2030")
        .encryptedSecurityCode("test_737")
        .holderName("John Smith")
        .type("scheme")
        .build(),
    RecurringProcessingModel1.SUBSCRIPTION,
    "YOUR_SHOPPER_REFERENCE"
)
.shopperEmail("s.hopper@test.com")
.shopperIp("192.0.2.1")
.build();

recurringApi.postStoredPaymentMethodsAsync(null, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "expiryMonth": "03",
  "expiryYear": "2030",
  "holderName": "John Smith",
  "id": "KHQC5N7G84BLNK43",
  "lastFour": "1111",
  "shopperReference": "YOUR_SHOPPER_REFERENCE",
  "type": "scheme"
}
```


# Delete-Stored Payment Methods-Stored Payment Method Id

Deletes the token identified in the path. The token can no longer be used with payment requests.

```java
CompletableFuture<ApiResponse<Void>> deleteStoredPaymentMethodsStoredPaymentMethodIdAsync(
    final String storedPaymentMethodId,
    final String shopperReference,
    final String merchantAccount)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `storedPaymentMethodId` | `String` | Template, Required | The unique identifier of the token. |
| `shopperReference` | `String` | Query, Required | Your reference to uniquely identify this shopper, for example user ID or account ID. Minimum length: 3 characters.<br><br>> Your reference must not include personally identifiable information (PII), for example name or email address. |
| `merchantAccount` | `String` | Query, Required | Your merchant account. |

## Response Type

`void`

## Example Usage

```java
String storedPaymentMethodId = "storedPaymentMethodId4";
String shopperReference = "shopperReference8";
String merchantAccount = "merchantAccount8";

recurringApi.deleteStoredPaymentMethodsStoredPaymentMethodIdAsync(storedPaymentMethodId, shopperReference, merchantAccount).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

