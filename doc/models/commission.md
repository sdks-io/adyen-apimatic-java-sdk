
# Commission

## Structure

`Commission`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FixedAmount` | `Long` | Optional | A fixed commission fee, in minor units. | Long getFixedAmount() | setFixedAmount(Long fixedAmount) |
| `VariablePercentage` | `Long` | Optional | A variable commission fee, in basis points. | Long getVariablePercentage() | setVariablePercentage(Long variablePercentage) |

## Example (as JSON)

```json
{
  "fixedAmount": 204,
  "variablePercentage": 112
}
```

