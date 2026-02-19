
# File 2

For `eap` **tls**. The certificate chain for the terminals. All terminals in the same network will use the same EAP client certificate.

## Structure

`File2`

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

