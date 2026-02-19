
# Mandate 1

The mandate details to initiate recurring transaction.

## Structure

`Mandate1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | `String` | Required | The billing amount (in minor units) of the recurring transactions. | String getAmount() | setAmount(String amount) |
| `AmountRule` | [`AmountRule`](../../doc/models/amount-rule.md) | Optional | The limitation rule of the billing amount.<br><br>Possible values:<br><br>* **max**: The transaction amount can not exceed the `amount`.<br><br>* **exact**: The transaction amount should be the same as the `amount`. | AmountRule getAmountRule() | setAmountRule(AmountRule amountRule) |
| `BillingAttemptsRule` | [`BillingAttemptsRule`](../../doc/models/billing-attempts-rule.md) | Optional | The rule to specify the period, within which the recurring debit can happen, relative to the mandate recurring date.<br><br>Possible values:<br><br>* **on**: On a specific date.<br><br>* **before**:  Before and on a specific date.<br><br>* **after**: On and after a specific date. | BillingAttemptsRule getBillingAttemptsRule() | setBillingAttemptsRule(BillingAttemptsRule billingAttemptsRule) |
| `BillingDay` | `String` | Optional | The number of the day, on which the recurring debit can happen. Should be within the same calendar month as the mandate recurring date.<br><br>Possible values: 1-31 based on the `frequency`. | String getBillingDay() | setBillingDay(String billingDay) |
| `Count` | `String` | Optional | The number of transactions that can be performed within the given frequency. | String getCount() | setCount(String count) |
| `EndsAt` | `String` | Required | End date of the billing plan, in YYYY-MM-DD format. | String getEndsAt() | setEndsAt(String endsAt) |
| `Frequency` | [`Frequency`](../../doc/models/frequency.md) | Required | The frequency with which a shopper should be charged.<br><br>Possible values: **adhoc**, **daily**, **weekly**, **biWeekly**, **monthly**, **quarterly**, **halfYearly**, **yearly**. | Frequency getFrequency() | setFrequency(Frequency frequency) |
| `Remarks` | `String` | Optional | The message shown by UPI to the shopper on the approval screen. | String getRemarks() | setRemarks(String remarks) |
| `StartsAt` | `String` | Optional | Start date of the billing plan, in YYYY-MM-DD format. By default, the transaction date. | String getStartsAt() | setStartsAt(String startsAt) |

## Example (as JSON)

```json
{
  "amount": "amount2",
  "amountRule": "max",
  "billingAttemptsRule": "after",
  "billingDay": "billingDay2",
  "count": "count4",
  "endsAt": "endsAt0",
  "frequency": "weekly",
  "remarks": "remarks4"
}
```

