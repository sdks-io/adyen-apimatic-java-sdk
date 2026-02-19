
# Mobile Pay

## Structure

`MobilePay`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `Type` | [`Type32`](../../doc/models/type-32.md) | Optional | **mobilepay**<br><br>**Default**: `Type32.MOBILEPAY` | Type32 getType() | setType(Type32 type) |

## Example (as JSON)

```json
{
  "type": "mobilepay",
  "checkoutAttemptId": "checkoutAttemptId0",
  "sdkData": "sdkData6"
}
```

