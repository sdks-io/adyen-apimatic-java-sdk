
# Bill Desk

## Structure

`BillDesk`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `Issuer` | `String` | Required | The issuer id of the shopper's selected bank. | String getIssuer() | setIssuer(String issuer) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `Type` | [`Type10`](../../doc/models/type-10.md) | Required | **billdesk** | Type10 getType() | setType(Type10 type) |

## Example (as JSON)

```json
{
  "checkoutAttemptId": "checkoutAttemptId6",
  "issuer": "issuer0",
  "sdkData": "sdkData0",
  "type": "billdesk_online"
}
```

