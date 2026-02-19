
# Android Apps Response

## Structure

`AndroidAppsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`List<AndroidApp>`](../../doc/models/android-app.md) | Optional | Apps uploaded for Android payment terminals. | List<AndroidApp> getData() | setData(List<AndroidApp> data) |

## Example (as JSON)

```json
{
  "data": [
    {
      "description": "description0",
      "errorCode": "errorCode6",
      "errors": [
        {
          "errorCode": "errorCode6",
          "terminalModels": [
            "terminalModels3",
            "terminalModels4"
          ]
        }
      ],
      "id": "id0",
      "label": "label0",
      "packageName": "packageName6",
      "status": "invalid"
    }
  ]
}
```

