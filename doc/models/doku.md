
# Doku

## Structure

`Doku`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `FirstName` | `String` | Required | The shopper's first name. | String getFirstName() | setFirstName(String firstName) |
| `LastName` | `String` | Required | The shopper's last name. | String getLastName() | setLastName(String lastName) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `ShopperEmail` | `String` | Required | The shopper's email. | String getShopperEmail() | setShopperEmail(String shopperEmail) |
| `Type` | [`Type19`](../../doc/models/type-19.md) | Required | **doku** | Type19 getType() | setType(Type19 type) |

## Example (as JSON)

```json
{
  "checkoutAttemptId": "checkoutAttemptId4",
  "firstName": "firstName6",
  "lastName": "lastName2",
  "sdkData": "sdkData2",
  "shopperEmail": "shopperEmail8",
  "type": "doku_bni_va"
}
```

