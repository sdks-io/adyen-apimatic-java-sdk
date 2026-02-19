
# Checkout Three Ds 2 Action

## Structure

`CheckoutThreeDs2Action`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AuthorisationToken` | `String` | Optional | A token needed to authorise a payment. | String getAuthorisationToken() | setAuthorisationToken(String authorisationToken) |
| `PaymentData` | `String` | Optional | Encoded payment data. | String getPaymentData() | setPaymentData(String paymentData) |
| `PaymentMethodType` | `String` | Optional | Specifies the payment method. | String getPaymentMethodType() | setPaymentMethodType(String paymentMethodType) |
| `Subtype` | `String` | Optional | A subtype of the token. | String getSubtype() | setSubtype(String subtype) |
| `Token` | `String` | Optional | A token to pass to the 3DS2 Component to get the fingerprint. | String getToken() | setToken(String token) |
| `Type` | `String` | Required, Constant | **threeDS2**<br><br>**Value**: `"threeDS2"` | String getType() | setType(String type) |
| `Url` | `String` | Optional | Specifies the URL to redirect to. | String getUrl() | setUrl(String url) |

## Example (as JSON)

```json
{
  "type": "threeDS2",
  "authorisationToken": "authorisationToken0",
  "paymentData": "paymentData8",
  "paymentMethodType": "paymentMethodType8",
  "subtype": "subtype8",
  "token": "token0"
}
```

