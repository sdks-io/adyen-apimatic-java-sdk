
# Additional Commission

## Structure

`AdditionalCommission`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BalanceAccountId` | `String` | Optional | Unique identifier of the balance account to which the additional commission is booked. | String getBalanceAccountId() | setBalanceAccountId(String balanceAccountId) |
| `FixedAmount` | `Long` | Optional | A fixed commission fee, in minor units. | Long getFixedAmount() | setFixedAmount(Long fixedAmount) |
| `VariablePercentage` | `Long` | Optional | A variable commission fee, in basis points. | Long getVariablePercentage() | setVariablePercentage(Long variablePercentage) |

## Example (as JSON)

```json
{
  "balanceAccountId": "balanceAccountId8",
  "fixedAmount": 254,
  "variablePercentage": 166
}
```

