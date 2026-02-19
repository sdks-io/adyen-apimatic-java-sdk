
# Opi 1

Settings for an Oracle Payment Interface (OPI) integration.

## Structure

`Opi1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EnablePayAtTable` | `Boolean` | Optional | Indicates if Pay at table is enabled. | Boolean getEnablePayAtTable() | setEnablePayAtTable(Boolean enablePayAtTable) |
| `PayAtTableStoreNumber` | `String` | Optional | The store number to use for Pay at Table. | String getPayAtTableStoreNumber() | setPayAtTableStoreNumber(String payAtTableStoreNumber) |
| `PayAtTableUrl` | `String` | Optional | The URL and port number used for Pay at Table communication. | String getPayAtTableUrl() | setPayAtTableUrl(String payAtTableUrl) |

## Example (as JSON)

```json
{
  "enablePayAtTable": false,
  "payAtTableStoreNumber": "payAtTableStoreNumber6",
  "payAtTableURL": "payAtTableURL6"
}
```

