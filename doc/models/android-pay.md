
# Android Pay

## Structure

`AndroidPay`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `Type` | [`Type5`](../../doc/models/type-5.md) | Optional | **androidpay**<br><br>**Default**: `Type5.ANDROIDPAY` | Type5 getType() | setType(Type5 type) |

## Example (as JSON)

```json
{
  "type": "androidpay",
  "checkoutAttemptId": "checkoutAttemptId2",
  "sdkData": "sdkData4"
}
```

