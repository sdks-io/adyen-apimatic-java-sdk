
# Affirm

## Structure

`Affirm`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `Type` | [`Type1`](../../doc/models/type-1.md) | Optional | **affirm**<br><br>**Default**: `Type1.AFFIRM` | Type1 getType() | setType(Type1 type) |

## Example (as JSON)

```json
{
  "type": "affirm",
  "checkoutAttemptId": "checkoutAttemptId6",
  "sdkData": "sdkData0"
}
```

