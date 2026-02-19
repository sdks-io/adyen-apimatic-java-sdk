
# Uninstall Android App Details

*This model accepts additional fields of type Object.*

## Structure

`UninstallAndroidAppDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AppId` | `String` | Optional | The unique identifier of the app to be uninstalled. | String getAppId() | setAppId(String appId) |
| `Type` | [`Type61`](../../doc/models/type-61.md) | Optional | Type of terminal action: Uninstall an Android app.<br><br>**Default**: `Type61.UNINSTALLANDROIDAPP` | Type61 getType() | setType(Type61 type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "type": "UninstallAndroidApp",
  "appId": "appId0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

