
# Voucher

## Structure

`Voucher`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `FirstName` | `String` | Required | The shopper's first name. | String getFirstName() | setFirstName(String firstName) |
| `LastName` | `String` | Required | The shopper's last name. | String getLastName() | setLastName(String lastName) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `ShopperEmail` | `String` | Required | The shopper's email. | String getShopperEmail() | setShopperEmail(String shopperEmail) |
| `TelephoneNumber` | `String` | Required | The shopper's contact number. It must have an international number format, for example **+31 20 779 1846**. Formats like **+31 (0)20 779 1846** or **0031 20 779 1846** are not accepted. | String getTelephoneNumber() | setTelephoneNumber(String telephoneNumber) |
| `Type` | [`Type24`](../../doc/models/type-24.md) | Required | **econtextvoucher** | Type24 getType() | setType(Type24 type) |

## Example (as JSON)

```json
{
  "checkoutAttemptId": "checkoutAttemptId4",
  "firstName": "firstName6",
  "lastName": "lastName2",
  "sdkData": "sdkData2",
  "shopperEmail": "shopperEmail2",
  "telephoneNumber": "telephoneNumber0",
  "type": "econtext_stores"
}
```

