
# Payment Method Group

## Structure

`PaymentMethodGroup`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | The name of the group. | String getName() | setName(String name) |
| `PaymentMethodData` | `String` | Optional | Echo data to be used if the payment method is displayed as part of this group. | String getPaymentMethodData() | setPaymentMethodData(String paymentMethodData) |
| `Type` | `String` | Optional | The unique code of the group. | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "name": "name0",
  "paymentMethodData": "paymentMethodData4",
  "type": "type0"
}
```

