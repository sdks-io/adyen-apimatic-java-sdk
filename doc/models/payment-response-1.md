
# Payment Response 1

Details about the payment method used in the transaction.
Only returned if `resultCode` is **Authorised**.

## Structure

`PaymentResponse1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Brand` | `String` | Optional | The card brand that the shopper used to pay. Only returned if `paymentMethod.type` is **scheme**. | String getBrand() | setBrand(String brand) |
| `Type` | `String` | Optional | The `paymentMethod.type` value used in the request. | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "brand": "brand2",
  "type": "type2"
}
```

