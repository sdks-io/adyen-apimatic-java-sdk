
# Response Additional Data Installments

## Structure

`ResponseAdditionalDataInstallments`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InstallmentPaymentDataInstallmentType` | `String` | Optional | Type of installment. The value of `installmentType` should be **IssuerFinanced**. | String getInstallmentPaymentDataInstallmentType() | setInstallmentPaymentDataInstallmentType(String installmentPaymentDataInstallmentType) |
| `InstallmentPaymentDataOptionItemNrAnnualPercentageRate` | `String` | Optional | Annual interest rate. | String getInstallmentPaymentDataOptionItemNrAnnualPercentageRate() | setInstallmentPaymentDataOptionItemNrAnnualPercentageRate(String installmentPaymentDataOptionItemNrAnnualPercentageRate) |
| `InstallmentPaymentDataOptionItemNrFirstInstallmentAmount` | `String` | Optional | First Installment Amount in minor units. | String getInstallmentPaymentDataOptionItemNrFirstInstallmentAmount() | setInstallmentPaymentDataOptionItemNrFirstInstallmentAmount(String installmentPaymentDataOptionItemNrFirstInstallmentAmount) |
| `InstallmentPaymentDataOptionItemNrInstallmentFee` | `String` | Optional | Installment fee amount in minor units. | String getInstallmentPaymentDataOptionItemNrInstallmentFee() | setInstallmentPaymentDataOptionItemNrInstallmentFee(String installmentPaymentDataOptionItemNrInstallmentFee) |
| `InstallmentPaymentDataOptionItemNrInterestRate` | `String` | Optional | Interest rate for the installment period. | String getInstallmentPaymentDataOptionItemNrInterestRate() | setInstallmentPaymentDataOptionItemNrInterestRate(String installmentPaymentDataOptionItemNrInterestRate) |
| `InstallmentPaymentDataOptionItemNrMaximumNumberOfInstallments` | `String` | Optional | Maximum number of installments possible for this payment. | String getInstallmentPaymentDataOptionItemNrMaximumNumberOfInstallments() | setInstallmentPaymentDataOptionItemNrMaximumNumberOfInstallments(String installmentPaymentDataOptionItemNrMaximumNumberOfInstallments) |
| `InstallmentPaymentDataOptionItemNrMinimumNumberOfInstallments` | `String` | Optional | Minimum number of installments possible for this payment. | String getInstallmentPaymentDataOptionItemNrMinimumNumberOfInstallments() | setInstallmentPaymentDataOptionItemNrMinimumNumberOfInstallments(String installmentPaymentDataOptionItemNrMinimumNumberOfInstallments) |
| `InstallmentPaymentDataOptionItemNrNumberOfInstallments` | `String` | Optional | Total number of installments possible for this payment. | String getInstallmentPaymentDataOptionItemNrNumberOfInstallments() | setInstallmentPaymentDataOptionItemNrNumberOfInstallments(String installmentPaymentDataOptionItemNrNumberOfInstallments) |
| `InstallmentPaymentDataOptionItemNrSubsequentInstallmentAmount` | `String` | Optional | Subsequent Installment Amount in minor units. | String getInstallmentPaymentDataOptionItemNrSubsequentInstallmentAmount() | setInstallmentPaymentDataOptionItemNrSubsequentInstallmentAmount(String installmentPaymentDataOptionItemNrSubsequentInstallmentAmount) |
| `InstallmentPaymentDataOptionItemNrTotalAmountDue` | `String` | Optional | Total amount in minor units. | String getInstallmentPaymentDataOptionItemNrTotalAmountDue() | setInstallmentPaymentDataOptionItemNrTotalAmountDue(String installmentPaymentDataOptionItemNrTotalAmountDue) |
| `InstallmentPaymentDataPaymentOptions` | `String` | Optional | Possible values:<br><br>* PayInInstallmentsOnly<br>* PayInFullOnly<br>* PayInFullOrInstallments | String getInstallmentPaymentDataPaymentOptions() | setInstallmentPaymentDataPaymentOptions(String installmentPaymentDataPaymentOptions) |
| `InstallmentsValue` | `String` | Optional | The number of installments that the payment amount should be charged with.<br><br>Example: 5<br><br>> Only relevant for card payments in countries that support installments. | String getInstallmentsValue() | setInstallmentsValue(String installmentsValue) |

## Example (as JSON)

```json
{
  "installmentPaymentData.installmentType": "installmentPaymentData.installmentType8",
  "installmentPaymentData.option[itemNr].annualPercentageRate": "installmentPaymentData.option[itemNr].annualPercentageRate2",
  "installmentPaymentData.option[itemNr].firstInstallmentAmount": "installmentPaymentData.option[itemNr].firstInstallmentAmount6",
  "installmentPaymentData.option[itemNr].installmentFee": "installmentPaymentData.option[itemNr].installmentFee8",
  "installmentPaymentData.option[itemNr].interestRate": "installmentPaymentData.option[itemNr].interestRate4"
}
```

