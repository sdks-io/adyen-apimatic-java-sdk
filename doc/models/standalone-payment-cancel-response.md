
# Standalone Payment Cancel Response

## Structure

`StandalonePaymentCancelResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantAccount` | `String` | Required | The merchant account that is used to process the payment. | String getMerchantAccount() | setMerchantAccount(String merchantAccount) |
| `PaymentReference` | `String` | Required | The [`reference`](https://docs.adyen.com/api-explorer/#/CheckoutService/latest/post/payments__reqParam_reference) of the payment to cancel. | String getPaymentReference() | setPaymentReference(String paymentReference) |
| `PspReference` | `String` | Required | Adyen's 16-character reference associated with the cancel request. | String getPspReference() | setPspReference(String pspReference) |
| `Reference` | `String` | Optional | Your reference for the cancel request. | String getReference() | setReference(String reference) |
| `Status` | `String` | Required, Constant | The status of your request. This will always have the value **received**.<br><br>**Value**: `"received"` | String getStatus() | setStatus(String status) |

## Example (as JSON)

```json
{
  "merchantAccount": "merchantAccount6",
  "paymentReference": "paymentReference2",
  "pspReference": "pspReference6",
  "status": "received",
  "reference": "reference2"
}
```

