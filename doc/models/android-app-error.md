
# Android App Error

## Structure

`AndroidAppError`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ErrorCode` | `String` | Optional | The error code of the Android app with the `status` of either **error** or **invalid**. | String getErrorCode() | setErrorCode(String errorCode) |
| `TerminalModels` | `List<String>` | Optional | The list of payment terminal models to which the returned `errorCode` applies. | List<String> getTerminalModels() | setTerminalModels(List<String> terminalModels) |

## Example (as JSON)

```json
{
  "errorCode": "errorCode6",
  "terminalModels": [
    "terminalModels3"
  ]
}
```

