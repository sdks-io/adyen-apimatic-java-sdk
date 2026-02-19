
# Install Android App Details

## Structure

`InstallAndroidAppDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AppId` | `String` | Optional | The unique identifier of the app to be installed. | String getAppId() | setAppId(String appId) |
| `Type` | [`Type27`](../../doc/models/type-27.md) | Optional | Type of terminal action: Install an Android app.<br><br>**Default**: `Type27.INSTALLANDROIDAPP` | Type27 getType() | setType(Type27 type) |

## Example (as JSON)

```json
{
  "type": "InstallAndroidApp",
  "appId": "appId6"
}
```

