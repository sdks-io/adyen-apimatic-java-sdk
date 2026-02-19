
# Url

## Structure

`Url`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Encrypted` | `Boolean` | Optional | Indicates if the message sent to this URL should be encrypted. | Boolean getEncrypted() | setEncrypted(Boolean encrypted) |
| `Password` | `String` | Optional | The password for authentication of the notifications. | String getPassword() | setPassword(String password) |
| `Url` | `String` | Optional | The URL in the format: http(s)://domain.com. | String getUrl() | setUrl(String url) |
| `Username` | `String` | Optional | The username for authentication of the notifications. | String getUsername() | setUsername(String username) |

## Example (as JSON)

```json
{
  "encrypted": false,
  "password": "password6",
  "url": "url6",
  "username": "username2"
}
```

