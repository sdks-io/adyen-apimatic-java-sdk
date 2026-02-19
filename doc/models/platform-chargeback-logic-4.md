
# Platform Chargeback Logic 4

Dictates the behavior of how a potential chargeback should be booked when using Adyen Platforms.

## Structure

`PlatformChargebackLogic4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Behavior` | [`Behavior`](../../doc/models/behavior.md) | Optional | The method of handling the chargeback.<br><br>Possible values: **deductFromLiableAccount**, **deductFromOneBalanceAccount**, **deductAccordingToSplitRatio**. | Behavior getBehavior() | setBehavior(Behavior behavior) |
| `CostAllocationAccount` | `String` | Optional | The unique identifier of the balance account to which the chargeback fees are booked. By default, the chargeback fees are booked to your liable balance account. | String getCostAllocationAccount() | setCostAllocationAccount(String costAllocationAccount) |
| `TargetAccount` | `String` | Optional | The unique identifier of the balance account against which the disputed amount is booked.<br><br>Required if `behavior` is **deductFromOneBalanceAccount**. | String getTargetAccount() | setTargetAccount(String targetAccount) |

## Example (as JSON)

```json
{
  "behavior": "deductAccordingToSplitRatio",
  "costAllocationAccount": "costAllocationAccount2",
  "targetAccount": "targetAccount0"
}
```

