
# Default Error Response Entity Exception

Standardized error response following RFC-7807 format

Find out more here: [https://www.rfc-editor.org/rfc/rfc7807](https://www.rfc-editor.org/rfc/rfc7807)

*This model accepts additional fields of type Object.*

## Structure

`DefaultErrorResponseEntityException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Detail` | `String` | Optional | A human-readable explanation specific to this occurrence of the problem. | String getDetail() | setDetail(String detail) |
| `ErrorCode` | `String` | Optional | Unique business error code. | String getErrorCode() | setErrorCode(String errorCode) |
| `Instance` | `String` | Optional | A URI that identifies the specific occurrence of the problem if applicable. | String getInstance() | setInstance(String instance) |
| `InvalidFields` | [`List<InvalidField>`](../../doc/models/invalid-field.md) | Optional | Array of fields with validation errors when applicable. | List<InvalidField> getInvalidFields() | setInvalidFields(List<InvalidField> invalidFields) |
| `RequestId` | `String` | Optional | The unique reference for the request. | String getRequestId() | setRequestId(String requestId) |
| `Status` | `Integer` | Optional | The HTTP status code. | Integer getStatus() | setStatus(Integer status) |
| `Title` | `String` | Optional | A short, human-readable summary of the problem type. | String getTitle() | setTitle(String title) |
| `Type` | `String` | Optional | A URI that identifies the validation error type. It points to human-readable documentation for the problem type. | String getType() | setType(String type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "detail": "detail0",
  "errorCode": "errorCode0",
  "instance": "instance0",
  "invalidFields": [
    {
      "name": "name6",
      "value": "value8",
      "message": "message6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "name": "name6",
      "value": "value8",
      "message": "message6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "requestId": "requestId6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

