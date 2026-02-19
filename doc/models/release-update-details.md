
# Release Update Details

## Structure

`ReleaseUpdateDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`Type53`](../../doc/models/type-53.md) | Optional | Type of terminal action: Update Release.<br><br>**Default**: `Type53.RELEASEUPDATE` | Type53 getType() | setType(Type53 type) |
| `UpdateAtFirstMaintenanceCall` | `Boolean` | Optional | Boolean flag that tells if the terminal should update at the first next maintenance call. If false, terminal will update on its configured reboot time. | Boolean getUpdateAtFirstMaintenanceCall() | setUpdateAtFirstMaintenanceCall(Boolean updateAtFirstMaintenanceCall) |

## Example (as JSON)

```json
{
  "type": "ReleaseUpdate",
  "updateAtFirstMaintenanceCall": false
}
```

