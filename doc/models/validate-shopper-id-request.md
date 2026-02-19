
# Validate Shopper Id Request

*This model accepts additional fields of type Object.*

## Structure

`ValidateShopperIdRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantAccount` | `String` | Required | The merchant account identifier, with which you want to process the transaction.<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `1000` | String getMerchantAccount() | setMerchantAccount(String merchantAccount) |
| `PaymentMethod` | [`ShopperIdPaymentMethod1`](../../doc/models/shopper-id-payment-method-1.md) | Required | paymentMethod | ShopperIdPaymentMethod1 getPaymentMethod() | setPaymentMethod(ShopperIdPaymentMethod1 paymentMethod) |
| `ShopperEmail` | `String` | Optional | **Constraints**: *Minimum Length*: `0`, *Maximum Length*: `300` | String getShopperEmail() | setShopperEmail(String shopperEmail) |
| `ShopperIp` | `String` | Optional | **Constraints**: *Minimum Length*: `0`, *Maximum Length*: `15` | String getShopperIp() | setShopperIp(String shopperIp) |
| `ShopperReference` | `String` | Optional | **Constraints**: *Minimum Length*: `0`, *Maximum Length*: `256` | String getShopperReference() | setShopperReference(String shopperReference) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "merchantAccount": "merchantAccount8",
  "paymentMethod": {
    "type": "ShopperIdPaymentMethod1",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "shopperEmail": "shopperEmail0",
  "shopperIP": "shopperIP4",
  "shopperReference": "shopperReference4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

