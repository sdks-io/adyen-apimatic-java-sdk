
# Pay to Payment Method

*This model accepts additional fields of type Object.*

## Structure

`PayToPaymentMethod`

## Inherits From

[`ShopperIdPaymentMethod`](../../doc/models/shopper-id-payment-method.md)

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ShopperReference` | `String` | Optional | **Constraints**: *Minimum Length*: `0`, *Maximum Length*: `256` | String getShopperReference() | setShopperReference(String shopperReference) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "type": "payTo",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "shopperReference": "shopperReference2"
}
```

