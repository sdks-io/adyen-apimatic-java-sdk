
# Pay by Bank

## Structure

`PayByBank`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `Issuer` | `String` | Optional | The PayByBank issuer value of the shopper's selected bank. | String getIssuer() | setIssuer(String issuer) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `Type` | `String` | Required, Constant | **paybybank**<br><br>**Value**: `"paybybank"` | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "type": "paybybank",
  "checkoutAttemptId": "checkoutAttemptId2",
  "issuer": "issuer6",
  "sdkData": "sdkData4"
}
```

