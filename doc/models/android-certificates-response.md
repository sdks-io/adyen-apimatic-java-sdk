
# Android Certificates Response

## Structure

`AndroidCertificatesResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`List<AndroidCertificate>`](../../doc/models/android-certificate.md) | Optional | Uploaded Android certificates for Android payment terminals. | List<AndroidCertificate> getData() | setData(List<AndroidCertificate> data) |

## Example (as JSON)

```json
{
  "data": [
    {
      "description": "description0",
      "extension": "extension6",
      "id": "id0",
      "name": "name0",
      "notAfter": "2016-03-13T12:52:32.123Z",
      "notBefore": "2016-03-13T12:52:32.123Z"
    }
  ]
}
```

