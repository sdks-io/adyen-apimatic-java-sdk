
# Installment Option

## Structure

`InstallmentOption`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MaxValue` | `Integer` | Optional | The maximum number of installments offered for this payment method. | Integer getMaxValue() | setMaxValue(Integer maxValue) |
| `Plans` | [`List<Plan1>`](../../doc/models/plan-1.md) | Optional | Defines the type of installment plan. If not set, defaults to **regular**.<br><br>Possible values:<br><br>* **regular**<br>* **revolving** | List<Plan1> getPlans() | setPlans(List<Plan1> plans) |
| `PreselectedValue` | `Integer` | Optional | Preselected number of installments offered for this payment method. | Integer getPreselectedValue() | setPreselectedValue(Integer preselectedValue) |
| `Values` | `List<Integer>` | Optional | An array of the number of installments that the shopper can choose from. For example, **[2,3,5]**. This cannot be specified simultaneously with `maxValue`. | List<Integer> getValues() | setValues(List<Integer> values) |

## Example (as JSON)

```json
{
  "maxValue": 0,
  "plans": [
    "nointerest_bonus",
    "refund_prctg",
    "regular"
  ],
  "preselectedValue": 100,
  "values": [
    222
  ]
}
```

