
# List External Terminal Actions Response

## Structure

`ListExternalTerminalActionsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`List<ExternalTerminalAction>`](../../doc/models/external-terminal-action.md) | Optional | The list of terminal actions. | List<ExternalTerminalAction> getData() | setData(List<ExternalTerminalAction> data) |

## Example (as JSON)

```json
{
  "data": [
    {
      "actionType": "actionType0",
      "config": "config6",
      "confirmedAt": "2016-03-13T12:52:32.123Z",
      "id": "id0",
      "result": "result4"
    },
    {
      "actionType": "actionType0",
      "config": "config6",
      "confirmedAt": "2016-03-13T12:52:32.123Z",
      "id": "id0",
      "result": "result4"
    },
    {
      "actionType": "actionType0",
      "config": "config6",
      "confirmedAt": "2016-03-13T12:52:32.123Z",
      "id": "id0",
      "result": "result4"
    }
  ]
}
```

