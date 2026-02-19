
# Terminal Product

## Structure

`TerminalProduct`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Description` | `String` | Optional | Information about items included and integration options. | String getDescription() | setDescription(String description) |
| `Id` | `String` | Optional | The unique identifier of the product. | String getId() | setId(String id) |
| `ItemsIncluded` | `List<String>` | Optional | A list of parts included in the terminal package. | List<String> getItemsIncluded() | setItemsIncluded(List<String> itemsIncluded) |
| `Name` | `String` | Optional | The descriptive name of the product. | String getName() | setName(String name) |
| `Price` | [`TerminalProductPrice2`](../../doc/models/terminal-product-price-2.md) | Optional | The price of the product. | TerminalProductPrice2 getPrice() | setPrice(TerminalProductPrice2 price) |

## Example (as JSON)

```json
{
  "description": "description6",
  "id": "id6",
  "itemsIncluded": [
    "itemsIncluded9"
  ],
  "name": "name6",
  "price": {
    "currency": "currency2",
    "value": 203.04
  }
}
```

