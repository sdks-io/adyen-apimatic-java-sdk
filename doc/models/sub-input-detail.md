
# Sub Input Detail

## Structure

`SubInputDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Configuration` | `Map<String, String>` | Optional | Configuration parameters for the required input. | Map<String, String> getConfiguration() | setConfiguration(Map<String, String> configuration) |
| `Items` | [`List<Item>`](../../doc/models/item.md) | Optional | In case of a select, the items to choose from. | List<Item> getItems() | setItems(List<Item> items) |
| `Key` | `String` | Optional | The value to provide in the result. | String getKey() | setKey(String key) |
| `Optional` | `Boolean` | Optional | True if this input is optional to provide. | Boolean getOptional() | setOptional(Boolean optional) |
| `Type` | `String` | Optional | The type of the required input. | String getType() | setType(String type) |
| `Value` | `String` | Optional | The value can be pre-filled, if available. | String getValue() | setValue(String value) |

## Example (as JSON)

```json
{
  "configuration": {
    "key0": "configuration0",
    "key1": "configuration9"
  },
  "items": [
    {
      "id": "id8",
      "name": "name8"
    }
  ],
  "key": "key4",
  "optional": false,
  "type": "type6"
}
```

