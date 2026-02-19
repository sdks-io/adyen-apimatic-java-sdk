
# File 4

For `eap` **tls**. The EAP intermediate certificate.

## Structure

`File4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | `String` | Required | The certificate content converted to a Base64-encoded string. | String getData() | setData(String data) |
| `Name` | `String` | Required | The name of the certificate. Must be unique across Wi-Fi profiles. | String getName() | setName(String name) |

## Example (as JSON)

```json
{
  "data": "data2",
  "name": "name2"
}
```

