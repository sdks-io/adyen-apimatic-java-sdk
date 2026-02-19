
# External Terminal Action

## Structure

`ExternalTerminalAction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ActionType` | `String` | Optional | The type of terminal action: **InstallAndroidApp**, **UninstallAndroidApp**, **InstallAndroidCertificate**, or **UninstallAndroidCertificate**. | String getActionType() | setActionType(String actionType) |
| `Config` | `String` | Optional | Technical information about the terminal action. | String getConfig() | setConfig(String config) |
| `ConfirmedAt` | `LocalDateTime` | Optional | The date and time when the action was carried out. | LocalDateTime getConfirmedAt() | setConfirmedAt(LocalDateTime confirmedAt) |
| `Id` | `String` | Optional | The unique ID of the terminal action. | String getId() | setId(String id) |
| `Result` | `String` | Optional | The result message for the action. | String getResult() | setResult(String result) |
| `ScheduledAt` | `LocalDateTime` | Optional | The date and time when the action was scheduled to happen. | LocalDateTime getScheduledAt() | setScheduledAt(LocalDateTime scheduledAt) |
| `Status` | `String` | Optional | The status of the terminal action: **pending**, **successful**, **failed**, **cancelled**, or **tryLater**. | String getStatus() | setStatus(String status) |
| `TerminalId` | `String` | Optional | The unique ID of the terminal that the action applies to. | String getTerminalId() | setTerminalId(String terminalId) |

## Example (as JSON)

```json
{
  "actionType": "actionType6",
  "config": "config2",
  "confirmedAt": "2016-03-13T12:52:32.123Z",
  "id": "id6",
  "result": "result0"
}
```

