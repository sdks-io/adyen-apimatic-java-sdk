
# Cellulant

## Structure

`Cellulant`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `Issuer` | `String` | Optional | The Cellulant issuer. | String getIssuer() | setIssuer(String issuer) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `Type` | [`Type15`](../../doc/models/type-15.md) | Optional | **Cellulant**<br><br>**Default**: `Type15.CELLULANT` | Type15 getType() | setType(Type15 type) |

## Example (as JSON)

```json
{
  "type": "cellulant",
  "checkoutAttemptId": "checkoutAttemptId0",
  "issuer": "issuer4",
  "sdkData": "sdkData6"
}
```

