
# Device Render Options

## Structure

`DeviceRenderOptions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SdkInterface` | [`SdkInterface`](../../doc/models/sdk-interface.md) | Optional | Supported SDK interface types.<br>Allowed values:<br><br>* native<br>* html<br>* both<br><br>**Default**: `SdkInterface.BOTH` | SdkInterface getSdkInterface() | setSdkInterface(SdkInterface sdkInterface) |
| `SdkUiType` | [`List<SdkUiType>`](../../doc/models/sdk-ui-type.md) | Optional | UI types supported for displaying specific challenges.<br>Allowed values:<br><br>* text<br>* singleSelect<br>* outOfBand<br>* otherHtml<br>* multiSelect | List<SdkUiType> getSdkUiType() | setSdkUiType(List<SdkUiType> sdkUiType) |

## Example (as JSON)

```json
{
  "sdkInterface": "both",
  "sdkUiType": [
    "singleSelect"
  ]
}
```

