
# Dragonpay

## Structure

`Dragonpay`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `Issuer` | `String` | Required | The Dragonpay issuer value of the shopper's selected bank. Set this to an **id** of a Dragonpay issuer to preselect it. | String getIssuer() | setIssuer(String issuer) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `ShopperEmail` | `String` | Optional | The shopper’s email address. | String getShopperEmail() | setShopperEmail(String shopperEmail) |
| `Type` | [`Type23`](../../doc/models/type-23.md) | Required | **dragonpay** | Type23 getType() | setType(Type23 type) |

## Example (as JSON)

```json
{
  "checkoutAttemptId": "checkoutAttemptId8",
  "issuer": "issuer2",
  "sdkData": "sdkData2",
  "shopperEmail": "shopperEmail6",
  "type": "dragonpay_otc_non_banking"
}
```

