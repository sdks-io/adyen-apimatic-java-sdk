
# Pay at Table

## Structure

`PayAtTable`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AuthenticationMethod` | [`AuthenticationMethod`](../../doc/models/authentication-method.md) | Optional | Allowed authentication methods: Magswipe, Manual Entry. | AuthenticationMethod getAuthenticationMethod() | setAuthenticationMethod(AuthenticationMethod authenticationMethod) |
| `EnablePayAtTable` | `Boolean` | Optional | Enable Pay at table. | Boolean getEnablePayAtTable() | setEnablePayAtTable(Boolean enablePayAtTable) |
| `PaymentInstrument` | [`PaymentInstrument`](../../doc/models/payment-instrument.md) | Optional | Sets the allowed payment instrument for Pay at table transactions.  Can be: **cash** or **card**. If not set, the terminal presents both options. | PaymentInstrument getPaymentInstrument() | setPaymentInstrument(PaymentInstrument paymentInstrument) |

## Example (as JSON)

```json
{
  "authenticationMethod": "MAGSWIPE",
  "enablePayAtTable": false,
  "paymentInstrument": "Cash"
}
```

