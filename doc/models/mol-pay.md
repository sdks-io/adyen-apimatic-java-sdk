
# Mol Pay

## Structure

`MolPay`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `Issuer` | `String` | Required | The shopper's bank. Specify this with the issuer value that corresponds to this bank. | String getIssuer() | setIssuer(String issuer) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `Type` | [`Type33`](../../doc/models/type-33.md) | Required | **molpay** | Type33 getType() | setType(Type33 type) |

## Example (as JSON)

```json
{
  "checkoutAttemptId": "checkoutAttemptId6",
  "issuer": "issuer0",
  "sdkData": "sdkData0",
  "type": "molpay_ebanking_fpx_MY"
}
```

