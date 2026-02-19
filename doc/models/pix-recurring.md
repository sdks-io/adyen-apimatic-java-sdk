
# Pix Recurring

## Structure

`PixRecurring`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BillingDate` | `String` | Optional | The date on which the shopper's payment method will be charged, in YYYY-MM-DD format. | String getBillingDate() | setBillingDate(String billingDate) |
| `BusinessDayOnly` | `Boolean` | Optional | Flag used to define whether liquidation can happen only on business days | Boolean getBusinessDayOnly() | setBusinessDayOnly(Boolean businessDayOnly) |
| `EndsAt` | `String` | Optional | End date of the billing plan, in YYYY-MM-DD format. The end date must align with the frequency and the start date of the billing plan. If left blank, the subscription will continue indefinitely unless it is cancelled by the shopper. | String getEndsAt() | setEndsAt(String endsAt) |
| `Frequency` | [`Frequency2`](../../doc/models/frequency-2.md) | Optional | The frequency at which the shopper will be charged. | Frequency2 getFrequency() | setFrequency(Frequency2 frequency) |
| `MinAmount` | [`Amount41`](../../doc/models/amount-41.md) | Optional | For a billing plan where the payment amounts are variable, the minimum amount to charge the shopper for each recurring payment. When a shopper approves the billing plan, they can also specify a maximum amount in their banking app. | Amount41 getMinAmount() | setMinAmount(Amount41 minAmount) |
| `OriginalPspReference` | `String` | Optional | The pspReference for the failed recurring payment. Find this in AUTHORISATION webhook you received after the billing date. | String getOriginalPspReference() | setOriginalPspReference(String originalPspReference) |
| `RecurringAmount` | [`Amount42`](../../doc/models/amount-42.md) | Optional | For a billing plan where the payment amount is fixed, the amount the shopper will be charged for each recurring payment. | Amount42 getRecurringAmount() | setRecurringAmount(Amount42 recurringAmount) |
| `RecurringStatement` | `String` | Optional | The text that that will be shown on the shopper's bank statement for the recurring payments. We recommend to add a descriptive text about the subscription to let your shoppers recognize your recurring payments.<br>Maximum length: 35 characters. | String getRecurringStatement() | setRecurringStatement(String recurringStatement) |
| `RetryPolicy` | `Boolean` | Optional | When set to true, you can retry for failed recurring payments. The default value is true. | Boolean getRetryPolicy() | setRetryPolicy(Boolean retryPolicy) |
| `StartsAt` | `String` | Optional | Start date of the billing plan, in YYYY-MM-DD format. The default value is the transaction date. | String getStartsAt() | setStartsAt(String startsAt) |

## Example (as JSON)

```json
{
  "billingDate": "billingDate0",
  "businessDayOnly": false,
  "endsAt": "endsAt8",
  "frequency": "yearly",
  "minAmount": {
    "currency": "currency6",
    "value": 156
  }
}
```

