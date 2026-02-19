
# Additional Commission 1

Defines whether to book an additional commission for payments to your user's balance account. The commission amount can be defined as a fixed amount (specified in minor units), a percentage (specified in basis points), or both.

## Structure

`AdditionalCommission1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BalanceAccountId` | `String` | Optional | Unique identifier of the balance account to which the additional commission is booked. | String getBalanceAccountId() | setBalanceAccountId(String balanceAccountId) |
| `FixedAmount` | `Long` | Optional | A fixed commission fee, in minor units. | Long getFixedAmount() | setFixedAmount(Long fixedAmount) |
| `VariablePercentage` | `Long` | Optional | A variable commission fee, in basis points. | Long getVariablePercentage() | setVariablePercentage(Long variablePercentage) |

## Example (as JSON)

```json
{
  "balanceAccountId": "balanceAccountId0",
  "fixedAmount": 246,
  "variablePercentage": 154
}
```

