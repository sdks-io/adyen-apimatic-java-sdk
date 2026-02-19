
# E Banking Finland

## Structure

`EBankingFinland`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `Issuer` | `String` | Optional | The Ebanking Finland issuer value of the shopper's selected bank. | String getIssuer() | setIssuer(String issuer) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `Type` | `String` | Required, Constant | **ebanking_FI**<br><br>**Value**: `"ebanking_FI"` | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "type": "ebanking_FI",
  "checkoutAttemptId": "checkoutAttemptId4",
  "issuer": "issuer8",
  "sdkData": "sdkData2"
}
```

