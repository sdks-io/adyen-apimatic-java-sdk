
# Checkout Native Redirect Action

## Structure

`CheckoutNativeRedirectAction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | `Map<String, String>` | Optional | When the redirect URL must be accessed via POST, use this data to post to the redirect URL. | Map<String, String> getData() | setData(Map<String, String> data) |
| `Method` | `String` | Optional | Specifies the HTTP method, for example GET or POST. | String getMethod() | setMethod(String method) |
| `NativeRedirectData` | `String` | Optional | Native SDK's redirect data containing the direct issuer link and state data that must be submitted to the /v1/nativeRedirect/redirectResult. | String getNativeRedirectData() | setNativeRedirectData(String nativeRedirectData) |
| `PaymentMethodType` | `String` | Optional | Specifies the payment method. | String getPaymentMethodType() | setPaymentMethodType(String paymentMethodType) |
| `Type` | `String` | Required, Constant | **nativeRedirect**<br><br>**Value**: `"nativeRedirect"` | String getType() | setType(String type) |
| `Url` | `String` | Optional | Specifies the URL to redirect to. | String getUrl() | setUrl(String url) |

## Example (as JSON)

```json
{
  "type": "nativeRedirect",
  "data": {
    "key0": "data5"
  },
  "method": "method6",
  "nativeRedirectData": "nativeRedirectData8",
  "paymentMethodType": "paymentMethodType2",
  "url": "url4"
}
```

