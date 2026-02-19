
# Token Mandate 2

Mandate details for the stored payment method.

## Structure

`TokenMandate2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountIdType` | `String` | Optional | The type of account identifier for the masked account number. | String getAccountIdType() | setAccountIdType(String accountIdType) |
| `Amount` | `String` | Required | The billing amount (in minor units) of the recurring transactions. | String getAmount() | setAmount(String amount) |
| `AmountRule` | [`AmountRule`](../../doc/models/amount-rule.md) | Optional | The limitation rule of the billing amount.<br><br>Possible values:<br><br>* **max**: The transaction amount can not exceed the `amount`.<br><br>* **exact**: The transaction amount should be the same as the `amount`. | AmountRule getAmountRule() | setAmountRule(AmountRule amountRule) |
| `BillingAttemptsRule` | [`BillingAttemptsRule`](../../doc/models/billing-attempts-rule.md) | Optional | The rule to specify the period, within which the recurring debit can happen, relative to the mandate recurring date.<br><br>Possible values:<br><br>* **on**: On a specific date.<br><br>* **before**:  Before and on a specific date.<br><br>* **after**: On and after a specific date. | BillingAttemptsRule getBillingAttemptsRule() | setBillingAttemptsRule(BillingAttemptsRule billingAttemptsRule) |
| `BillingDay` | `String` | Optional | The number of the day, on which the recurring debit can happen. Should be within the same calendar month as the mandate recurring date.<br><br>Possible values: 1-31 based on the `frequency`. | String getBillingDay() | setBillingDay(String billingDay) |
| `Count` | `String` | Optional | The number of transactions that can be performed within the given frequency. | String getCount() | setCount(String count) |
| `Currency` | `String` | Required | The three-character [ISO currency code](https://docs.adyen.com/development-resources/currency-codes). | String getCurrency() | setCurrency(String currency) |
| `EndsAt` | `String` | Required | End date of the billing plan, in YYYY-MM-DD format. | String getEndsAt() | setEndsAt(String endsAt) |
| `Frequency` | [`Frequency`](../../doc/models/frequency.md) | Required | The frequency with which a shopper should be charged.<br><br>Possible values: **adhoc**, **daily**, **weekly**, **biWeekly**, **monthly**, **quarterly**, **halfYearly**, **yearly**. | Frequency getFrequency() | setFrequency(Frequency frequency) |
| `MandateId` | `String` | Required | The unique identifier of the mandate. | String getMandateId() | setMandateId(String mandateId) |
| `MaskedAccountId` | `String` | Optional | The masked account number associated with the mandate. | String getMaskedAccountId() | setMaskedAccountId(String maskedAccountId) |
| `ProviderId` | `String` | Required | The provider-specific identifier for this mandate. | String getProviderId() | setProviderId(String providerId) |
| `Remarks` | `String` | Optional | Additional remarks or notes about the mandate. | String getRemarks() | setRemarks(String remarks) |
| `StartsAt` | `String` | Optional | Start date of the billing plan, in YYYY-MM-DD format. By default, the transaction date. | String getStartsAt() | setStartsAt(String startsAt) |
| `Status` | `String` | Required | The status of the mandate. Examples : active, revoked, completed, expired | String getStatus() | setStatus(String status) |
| `TxVariant` | `String` | Required | The transaction variant used for this mandate. | String getTxVariant() | setTxVariant(String txVariant) |

## Example (as JSON)

```json
{
  "accountIdType": "accountIdType8",
  "amount": "amount0",
  "amountRule": "max",
  "billingAttemptsRule": "on",
  "billingDay": "billingDay0",
  "count": "count4",
  "currency": "currency8",
  "endsAt": "endsAt8",
  "frequency": "halfYearly",
  "mandateId": "mandateId0",
  "providerId": "providerId2",
  "status": "status0",
  "txVariant": "txVariant6"
}
```

