
# Validate Shopper Id Response

*This model accepts additional fields of type Object.*

## Structure

`ValidateShopperIdResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Reason` | `String` | Optional | Reason for the result. | String getReason() | setReason(String reason) |
| `Result` | [`Result1`](../../doc/models/result-1.md) | Optional | Result of the validation. Ex: valid, invalid, unknown | Result1 getResult() | setResult(Result1 result) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "reason": "reason8",
  "result": "INVALID",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

