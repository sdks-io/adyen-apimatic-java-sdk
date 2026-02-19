
# Payment Reversal Response

## Structure

`PaymentReversalResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantAccount` | `String` | Required | The merchant account that is used to process the payment. | String getMerchantAccount() | setMerchantAccount(String merchantAccount) |
| `PaymentPspReference` | `String` | Required | The [`pspReference`](https://docs.adyen.com/api-explorer/Checkout/latest/post/payments#responses-200-pspReference) of the payment to reverse. | String getPaymentPspReference() | setPaymentPspReference(String paymentPspReference) |
| `PspReference` | `String` | Required | Adyen's 16-character reference associated with the reversal request. | String getPspReference() | setPspReference(String pspReference) |
| `Reference` | `String` | Optional | Your reference for the reversal request. | String getReference() | setReference(String reference) |
| `Status` | `String` | Required, Constant | The status of your request. This will always have the value **received**.<br><br>**Value**: `"received"` | String getStatus() | setStatus(String status) |

## Example (as JSON)

```json
{
  "merchantAccount": "merchantAccount4",
  "paymentPspReference": "paymentPspReference0",
  "pspReference": "pspReference6",
  "status": "received",
  "reference": "reference2"
}
```

