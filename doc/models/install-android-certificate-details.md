
# Install Android Certificate Details

## Structure

`InstallAndroidCertificateDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CertificateId` | `String` | Optional | The unique identifier of the certificate to be installed. | String getCertificateId() | setCertificateId(String certificateId) |
| `Type` | [`Type37`](../../doc/models/type-37.md) | Optional | Type of terminal action: Install an Android certificate.<br><br>**Default**: `Type37.INSTALLANDROIDCERTIFICATE` | Type37 getType() | setType(Type37 type) |

## Example (as JSON)

```json
{
  "type": "InstallAndroidCertificate",
  "certificateId": "certificateId6"
}
```

