
# Invalid Field

*This model accepts additional fields of type Object.*

## Structure

`InvalidField`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | The field that has an invalid value. | String getName() | setName(String name) |
| `Value` | `String` | Required | The invalid value. | String getValue() | setValue(String value) |
| `Message` | `String` | Required | Description of the validation error. | String getMessage() | setMessage(String message) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "name": "name8",
  "value": "value0",
  "message": "message2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

