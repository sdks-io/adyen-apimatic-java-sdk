
# Rest Service Error Exception

*This model accepts additional fields of type Object.*

## Structure

`RestServiceErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Detail` | `String` | Required | A human-readable explanation specific to this occurrence of the problem. | String getDetail() | setDetail(String detail) |
| `ErrorCode` | `String` | Required | A code that identifies the problem type. | String getErrorCode() | setErrorCode(String errorCode) |
| `Instance` | `String` | Optional | A unique URI that identifies the specific occurrence of the problem. | String getInstance() | setInstance(String instance) |
| `InvalidFields` | [`List<InvalidField>`](../../doc/models/invalid-field.md) | Optional | Detailed explanation of each validation error, when applicable. | List<InvalidField> getInvalidFields() | setInvalidFields(List<InvalidField> invalidFields) |
| `RequestId` | `String` | Optional | A unique reference for the request, essentially the same as `pspReference`. | String getRequestId() | setRequestId(String requestId) |
| `Response` | `Object` | Optional | JSON response payload. | Object getResponse() | setResponse(Object response) |
| `Status` | `int` | Required | The HTTP status code. | int getStatus() | setStatus(int status) |
| `Title` | `String` | Required | A short, human-readable summary of the problem type. | String getTitle() | setTitle(String title) |
| `Type` | `String` | Required | A URI that identifies the problem type, pointing to human-readable documentation on this problem type. | String getType() | setType(String type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "detail": "detail8",
  "errorCode": "errorCode8",
  "instance": "instance8",
  "invalidFields": [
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
  "requestId": "requestId4",
  "response": {
    "key1": "val1",
    "key2": "val2"
  },
  "status": 158,
  "title": "title8",
  "type": "type2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

