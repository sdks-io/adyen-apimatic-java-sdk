
# Payment Response 3

Only returned for `resultCode`: **Authorised**.
Details about the payment method used in the transaction.

## Structure

`PaymentResponse3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Brand` | `String` | Optional | The card brand that the shopper used to pay. Only returned if `paymentMethod.type` is **scheme**. | String getBrand() | setBrand(String brand) |
| `Type` | `String` | Optional | The `paymentMethod.type` value used in the request. | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "brand": "brand6",
  "type": "type2"
}
```

