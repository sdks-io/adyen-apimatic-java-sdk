
# Additional Data Ratepay

## Structure

`AdditionalDataRatepay`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RatepayInstallmentAmount` | `String` | Optional | Amount the customer has to pay each month. | String getRatepayInstallmentAmount() | setRatepayInstallmentAmount(String ratepayInstallmentAmount) |
| `RatepayInterestRate` | `String` | Optional | Interest rate of this installment. | String getRatepayInterestRate() | setRatepayInterestRate(String ratepayInterestRate) |
| `RatepayLastInstallmentAmount` | `String` | Optional | Amount of the last installment. | String getRatepayLastInstallmentAmount() | setRatepayLastInstallmentAmount(String ratepayLastInstallmentAmount) |
| `RatepayPaymentFirstday` | `String` | Optional | Calendar day of the first payment. | String getRatepayPaymentFirstday() | setRatepayPaymentFirstday(String ratepayPaymentFirstday) |
| `RatepaydataDeliveryDate` | `String` | Optional | Date the merchant delivered the goods to the customer. | String getRatepaydataDeliveryDate() | setRatepaydataDeliveryDate(String ratepaydataDeliveryDate) |
| `RatepaydataDueDate` | `String` | Optional | Date by which the customer must settle the payment. | String getRatepaydataDueDate() | setRatepaydataDueDate(String ratepaydataDueDate) |
| `RatepaydataInvoiceDate` | `String` | Optional | Invoice date, defined by the merchant. If not included, the invoice date is set to the delivery date. | String getRatepaydataInvoiceDate() | setRatepaydataInvoiceDate(String ratepaydataInvoiceDate) |
| `RatepaydataInvoiceId` | `String` | Optional | Identification name or number for the invoice, defined by the merchant. | String getRatepaydataInvoiceId() | setRatepaydataInvoiceId(String ratepaydataInvoiceId) |

## Example (as JSON)

```json
{
  "ratepay.installmentAmount": "ratepay.installmentAmount4",
  "ratepay.interestRate": "ratepay.interestRate8",
  "ratepay.lastInstallmentAmount": "ratepay.lastInstallmentAmount0",
  "ratepay.paymentFirstday": "ratepay.paymentFirstday2",
  "ratepaydata.deliveryDate": "ratepaydata.deliveryDate2"
}
```

