
# Givex Info 1

Details to provide if `type` is **givex**.

## Structure

`GivexInfo1`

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
  "currencyCode": "currencyCode0",
  "password": "password4",
  "paymentFlow": "Ecommerce",
  "username": "username0"
}
```

