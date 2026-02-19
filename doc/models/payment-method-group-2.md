
# Payment Method Group 2

The group where this payment method belongs to.

## Structure

`PaymentMethodGroup2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | The name of the group. | String getName() | setName(String name) |
| `PaymentMethodData` | `String` | Optional | Echo data to be used if the payment method is displayed as part of this group. | String getPaymentMethodData() | setPaymentMethodData(String paymentMethodData) |
| `Type` | `String` | Optional | The unique code of the group. | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "name": "name2",
  "paymentMethodData": "paymentMethodData6",
  "type": "type8"
}
```

