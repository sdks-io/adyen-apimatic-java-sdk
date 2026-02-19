
# Payment Details

## Structure

`PaymentDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `Type` | [`Type38`](../../doc/models/type-38.md) | Optional | The payment method type. | Type38 getType() | setType(Type38 type) |

## Example (as JSON)

```json
{
  "checkoutAttemptId": "checkoutAttemptId2",
  "sdkData": "sdkData4",
  "type": "molpay_boost"
}
```

