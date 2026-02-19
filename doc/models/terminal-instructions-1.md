
# Terminal Instructions 1

Settings to define the behaviour of the payment terminal.

## Structure

`TerminalInstructions1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AdyenAppRestart` | `Boolean` | Optional | Indicates whether the Adyen app on the payment terminal restarts automatically when the configuration is updated. | Boolean getAdyenAppRestart() | setAdyenAppRestart(Boolean adyenAppRestart) |

## Example (as JSON)

```json
{
  "adyenAppRestart": false
}
```

