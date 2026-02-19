
# Service Error Exception

*This model accepts additional fields of type Object.*

## Structure

`ServiceErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AdditionalData` | `Map<String, String>` | Optional | Contains additional information about the payment. Some data fields are included only if you select them first. Go to **Customer Area** > **Developers** > **Additional data**. | Map<String, String> getAdditionalData() | setAdditionalData(Map<String, String> additionalData) |
| `ErrorCode` | `String` | Optional | The error code mapped to the error message. | String getErrorCode() | setErrorCode(String errorCode) |
| `ErrorType` | `String` | Optional | The category of the error. | String getErrorType() | setErrorType(String errorType) |
| `Message` | `String` | Optional | A short explanation of the issue. | String getMessageField() | setMessageField(String messageField) |
| `PspReference` | `String` | Optional | The PSP reference of the payment. | String getPspReference() | setPspReference(String pspReference) |
| `Status` | `Integer` | Optional | The HTTP response status. | Integer getStatus() | setStatus(Integer status) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "additionalData": {
    "key0": "additionalData0"
  },
  "errorCode": "errorCode6",
  "errorType": "errorType0",
  "message": "message0",
  "pspReference": "pspReference8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

