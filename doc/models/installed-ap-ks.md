
# Installed Ap Ks

## Structure

`InstalledApKs`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ConfirmationDate` | `LocalDateTime` | Optional | The date and time when the app was installed. | LocalDateTime getConfirmationDate() | setConfirmationDate(LocalDateTime confirmationDate) |
| `PackageName` | `String` | Optional | The package name of the app. | String getPackageName() | setPackageName(String packageName) |
| `VersionName` | `String` | Optional | The version name of the app. | String getVersionName() | setVersionName(String versionName) |

## Example (as JSON)

```json
{
  "confirmationDate": "2016-03-13T12:52:32.123Z",
  "packageName": "packageName8",
  "versionName": "versionName8"
}
```

