
# Givex Info

## Structure

`GivexInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrencyCode` | `String` | Required | The three-character ISO currency code, such as **EUR**. | String getCurrencyCode() | setCurrencyCode(String currencyCode) |
| `Password` | `String` | Required | The password provided by the acquirer. | String getPassword() | setPassword(String password) |
| `PaymentFlow` | [`PaymentFlow`](../../doc/models/payment-flow.md) | Required | The sales channel used for the payment. | PaymentFlow getPaymentFlow() | setPaymentFlow(PaymentFlow paymentFlow) |
| `Username` | `String` | Required | The username provided by the acquirer. | String getUsername() | setUsername(String username) |

## Example (as JSON)

```json
{
  "currencyCode": "currencyCode2",
  "password": "password6",
  "paymentFlow": "Ecommerce",
  "username": "username8"
}
```

