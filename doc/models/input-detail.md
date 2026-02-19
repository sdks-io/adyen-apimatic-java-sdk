
# Input Detail

## Structure

`InputDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Configuration` | `Map<String, String>` | Optional | Configuration parameters for the required input. | Map<String, String> getConfiguration() | setConfiguration(Map<String, String> configuration) |
| `Details` | [`List<SubInputDetail>`](../../doc/models/sub-input-detail.md) | Optional | Input details can also be provided recursively. | List<SubInputDetail> getDetails() | setDetails(List<SubInputDetail> details) |
| `InputDetails` | [`List<SubInputDetail>`](../../doc/models/sub-input-detail.md) | Optional | Input details can also be provided recursively (deprecated). | List<SubInputDetail> getInputDetails() | setInputDetails(List<SubInputDetail> inputDetails) |
| `ItemSearchUrl` | `String` | Optional | In case of a select, the URL from which to query the items. | String getItemSearchUrl() | setItemSearchUrl(String itemSearchUrl) |
| `Items` | [`List<Item>`](../../doc/models/item.md) | Optional | In case of a select, the items to choose from. | List<Item> getItems() | setItems(List<Item> items) |
| `Key` | `String` | Optional | The value to provide in the result. | String getKey() | setKey(String key) |
| `Optional` | `Boolean` | Optional | True if this input value is optional. | Boolean getOptional() | setOptional(Boolean optional) |
| `Type` | `String` | Optional | The type of the required input. | String getType() | setType(String type) |
| `Value` | `String` | Optional | The value can be pre-filled, if available. | String getValue() | setValue(String value) |

## Example (as JSON)

```json
{
  "configuration": {
    "key0": "configuration0",
    "key1": "configuration1",
    "key2": "configuration2"
  },
  "details": [
    {
      "configuration": {
        "key0": "configuration6",
        "key1": "configuration7"
      },
      "items": [
        {
          "id": "id8",
          "name": "name8"
        }
      ],
      "key": "key0",
      "optional": false,
      "type": "type0"
    },
    {
      "configuration": {
        "key0": "configuration6",
        "key1": "configuration7"
      },
      "items": [
        {
          "id": "id8",
          "name": "name8"
        }
      ],
      "key": "key0",
      "optional": false,
      "type": "type0"
    },
    {
      "configuration": {
        "key0": "configuration6",
        "key1": "configuration7"
      },
      "items": [
        {
          "id": "id8",
          "name": "name8"
        }
      ],
      "key": "key0",
      "optional": false,
      "type": "type0"
    }
  ],
  "inputDetails": [
    {
      "configuration": {
        "key0": "configuration6"
      },
      "items": [
        {
          "id": "id8",
          "name": "name8"
        },
        {
          "id": "id8",
          "name": "name8"
        },
        {
          "id": "id8",
          "name": "name8"
        }
      ],
      "key": "key0",
      "optional": false,
      "type": "type0"
    },
    {
      "configuration": {
        "key0": "configuration6"
      },
      "items": [
        {
          "id": "id8",
          "name": "name8"
        },
        {
          "id": "id8",
          "name": "name8"
        },
        {
          "id": "id8",
          "name": "name8"
        }
      ],
      "key": "key0",
      "optional": false,
      "type": "type0"
    }
  ],
  "itemSearchUrl": "itemSearchUrl0",
  "items": [
    {
      "id": "id8",
      "name": "name8"
    },
    {
      "id": "id8",
      "name": "name8"
    }
  ]
}
```

