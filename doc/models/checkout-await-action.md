
# Checkout Await Action

## Structure

`CheckoutAwaitAction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PaymentData` | `String` | Optional | Encoded payment data. | String getPaymentData() | setPaymentData(String paymentData) |
| `PaymentMethodType` | `String` | Optional | Specifies the payment method. | String getPaymentMethodType() | setPaymentMethodType(String paymentMethodType) |
| `Type` | `String` | Required, Constant | **await**<br><br>**Value**: `"await"` | String getType() | setType(String type) |
| `Url` | `String` | Optional | Specifies the URL to redirect to. | String getUrl() | setUrl(String url) |

## Example (as JSON)

```json
{
  "type": "await",
  "paymentData": "paymentData8",
  "paymentMethodType": "paymentMethodType8",
  "url": "url0"
}
```

