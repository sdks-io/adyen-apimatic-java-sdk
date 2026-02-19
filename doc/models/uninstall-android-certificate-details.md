
# Uninstall Android Certificate Details

*This model accepts additional fields of type Object.*

## Structure

`UninstallAndroidCertificateDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CertificateId` | `String` | Optional | The unique identifier of the certificate to be uninstalled. | String getCertificateId() | setCertificateId(String certificateId) |
| `Type` | [`Type71`](../../doc/models/type-71.md) | Optional | Type of terminal action: Uninstall an Android certificate.<br><br>**Default**: `Type71.UNINSTALLANDROIDCERTIFICATE` | Type71 getType() | setType(Type71 type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "type": "UninstallAndroidCertificate",
  "certificateId": "certificateId6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

