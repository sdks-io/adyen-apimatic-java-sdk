
# Checkout Session Installment Option

## Structure

`CheckoutSessionInstallmentOption`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Plans` | [`List<Plan1>`](../../doc/models/plan-1.md) | Optional | Defines the type of installment plan. If not set, defaults to **regular**.<br><br>Possible values:<br><br>* **regular**<br>* **revolving**<br>* **bonus**<br>* **with_interest**<br>* **buynow_paylater**<br>* **nointerest_bonus**<br>* **interest_bonus**<br>* **refund_prctg**<br>* **nointeres_refund_prctg**<br>* **interes_refund_prctg** | List<Plan1> getPlans() | setPlans(List<Plan1> plans) |
| `PreselectedValue` | `Integer` | Optional | Preselected number of installments offered for this payment method. | Integer getPreselectedValue() | setPreselectedValue(Integer preselectedValue) |
| `Values` | `List<Integer>` | Optional | An array of the number of installments that the shopper can choose from. For example, **[2,3,5]**. This cannot be specified simultaneously with `maxValue`. | List<Integer> getValues() | setValues(List<Integer> values) |

## Example (as JSON)

```json
{
  "plans": [
    "buynow_paylater",
    "interes_refund_prctg"
  ],
  "preselectedValue": 78,
  "values": [
    244,
    245
  ]
}
```

