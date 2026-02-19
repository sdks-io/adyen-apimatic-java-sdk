
# Checkout Delegated Authentication Action

## Structure

`CheckoutDelegatedAuthenticationAction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AuthorisationToken` | `String` | Optional | A token needed to authorise a payment. | String getAuthorisationToken() | setAuthorisationToken(String authorisationToken) |
| `PaymentData` | `String` | Optional | Encoded payment data. | String getPaymentData() | setPaymentData(String paymentData) |
| `PaymentMethodType` | `String` | Optional | Specifies the payment method. | String getPaymentMethodType() | setPaymentMethodType(String paymentMethodType) |
| `Token` | `String` | Optional | A token to pass to the delegatedAuthentication component. | String getToken() | setToken(String token) |
| `Type` | `String` | Required, Constant | **delegatedAuthentication**<br><br>**Value**: `"delegatedAuthentication"` | String getType() | setType(String type) |
| `Url` | `String` | Optional | Specifies the URL to redirect to. | String getUrl() | setUrl(String url) |

## Example (as JSON)

```json
{
  "type": "delegatedAuthentication",
  "authorisationToken": "authorisationToken4",
  "paymentData": "paymentData2",
  "paymentMethodType": "paymentMethodType2",
  "token": "token4",
  "url": "url4"
}
```

