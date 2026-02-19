
# Delivery Method

## Structure

`DeliveryMethod`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | [`Amount23`](../../doc/models/amount-23.md) | Optional | The cost of this delivery method. | Amount23 getAmount() | setAmount(Amount23 amount) |
| `Description` | `String` | Optional | The name of the delivery method as shown to the shopper. | String getDescription() | setDescription(String description) |
| `Reference` | `String` | Optional | The reference of the delivery method. | String getReference() | setReference(String reference) |
| `Selected` | `Boolean` | Optional | If you display the PayPal lightbox with delivery methods, set to **true** for the delivery method that is selected. Only one delivery method can be selected at a time. | Boolean getSelected() | setSelected(Boolean selected) |
| `Type` | [`Type18`](../../doc/models/type-18.md) | Optional | The type of the delivery method. | Type18 getType() | setType(Type18 type) |

## Example (as JSON)

```json
{
  "amount": {
    "currency": "currency2",
    "value": 110
  },
  "description": "description6",
  "reference": "reference0",
  "selected": false,
  "type": "Shipping"
}
```

