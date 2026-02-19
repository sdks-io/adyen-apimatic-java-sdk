
# File

## Structure

`File`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | `String` | Required | The certificate content converted to a Base64-encoded string. | String getData() | setData(String data) |
| `Name` | `String` | Required | The name of the certificate. Must be unique across Wi-Fi profiles. | String getName() | setName(String name) |

## Example (as JSON)

```json
{
  "data": "data0",
  "name": "name0"
}
```

