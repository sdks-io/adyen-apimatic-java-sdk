
# Checkout Order Response 1

Contains updated information regarding the order in case order information was provided in the request.

## Structure

`CheckoutOrderResponse1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | [`Amount11`](../../doc/models/amount-11.md) | Optional | The initial amount of the order. | Amount11 getAmount() | setAmount(Amount11 amount) |
| `ExpiresAt` | `String` | Optional | The expiry date for the order. | String getExpiresAt() | setExpiresAt(String expiresAt) |
| `OrderData` | `String` | Optional | The encrypted order data. | String getOrderData() | setOrderData(String orderData) |
| `PspReference` | `String` | Required | The `pspReference` that belongs to the order. | String getPspReference() | setPspReference(String pspReference) |
| `Reference` | `String` | Optional | The merchant reference for the order. | String getReference() | setReference(String reference) |
| `RemainingAmount` | [`Amount12`](../../doc/models/amount-12.md) | Optional | The updated remaining amount. | Amount12 getRemainingAmount() | setRemainingAmount(Amount12 remainingAmount) |

## Example (as JSON)

```json
{
  "amount": {
    "currency": "currency2",
    "value": 110
  },
  "expiresAt": "expiresAt0",
  "orderData": "orderData6",
  "pspReference": "pspReference6",
  "reference": "reference0",
  "remainingAmount": {
    "currency": "currency6",
    "value": 156
  }
}
```

