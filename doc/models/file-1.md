
# File 1

For `authType` **wpa-eap** or **wpa2-eap**. The root certificate from the CA that signed the certificate of the RADIUS server that is part of your wireless network.

## Structure

`File1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | `String` | Required | The certificate content converted to a Base64-encoded string. | String getData() | setData(String data) |
| `Name` | `String` | Required | The name of the certificate. Must be unique across Wi-Fi profiles. | String getName() | setName(String name) |

## Example (as JSON)

```json
{
  "data": "data6",
  "name": "name6"
}
```

