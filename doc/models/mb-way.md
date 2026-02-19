
# Mb Way

## Structure

`MbWay`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `ShopperEmail` | `String` | Required | - | String getShopperEmail() | setShopperEmail(String shopperEmail) |
| `TelephoneNumber` | `String` | Required | - | String getTelephoneNumber() | setTelephoneNumber(String telephoneNumber) |
| `Type` | [`Type31`](../../doc/models/type-31.md) | Optional | **mbway**<br><br>**Default**: `Type31.MBWAY` | Type31 getType() | setType(Type31 type) |

## Example (as JSON)

```json
{
  "shopperEmail": "shopperEmail4",
  "telephoneNumber": "telephoneNumber4",
  "type": "mbway",
  "checkoutAttemptId": "checkoutAttemptId8",
  "sdkData": "sdkData8"
}
```

