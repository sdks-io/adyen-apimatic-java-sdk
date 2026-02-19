
# Android Certificate

## Structure

`AndroidCertificate`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Description` | `String` | Optional | The description that was provided when uploading the certificate. | String getDescription() | setDescription(String description) |
| `Extension` | `String` | Optional | The file format of the certificate, as indicated by the file extension. For example, **.cert** or **.pem**. | String getExtension() | setExtension(String extension) |
| `Id` | `String` | Required | The unique identifier of the certificate. | String getId() | setId(String id) |
| `Name` | `String` | Optional | The file name of the certificate. For example, **mycert**. | String getName() | setName(String name) |
| `NotAfter` | `LocalDateTime` | Optional | The date when the certificate stops to be valid. | LocalDateTime getNotAfter() | setNotAfter(LocalDateTime notAfter) |
| `NotBefore` | `LocalDateTime` | Optional | The date when the certificate starts to be valid. | LocalDateTime getNotBefore() | setNotBefore(LocalDateTime notBefore) |
| `Status` | `String` | Optional | The status of the certificate. | String getStatus() | setStatus(String status) |

## Example (as JSON)

```json
{
  "description": "description8",
  "extension": "extension4",
  "id": "id8",
  "name": "name8",
  "notAfter": "2016-03-13T12:52:32.123Z",
  "notBefore": "2016-03-13T12:52:32.123Z"
}
```

