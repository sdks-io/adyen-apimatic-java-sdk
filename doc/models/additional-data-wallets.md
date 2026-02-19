
# Additional Data Wallets

## Structure

`AdditionalDataWallets`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AndroidpayToken` | `String` | Optional | The Android Pay token retrieved from the SDK. | String getAndroidpayToken() | setAndroidpayToken(String androidpayToken) |
| `MasterpassTransactionId` | `String` | Optional | The Mastercard Masterpass Transaction ID retrieved from the SDK. | String getMasterpassTransactionId() | setMasterpassTransactionId(String masterpassTransactionId) |
| `PaymentToken` | `String` | Optional | The Apple Pay token retrieved from the SDK. | String getPaymentToken() | setPaymentToken(String paymentToken) |
| `PaywithgoogleToken` | `String` | Optional | The Google Pay token retrieved from the SDK. | String getPaywithgoogleToken() | setPaywithgoogleToken(String paywithgoogleToken) |
| `SamsungpayToken` | `String` | Optional | The Samsung Pay token retrieved from the SDK. | String getSamsungpayToken() | setSamsungpayToken(String samsungpayToken) |
| `VisacheckoutCallId` | `String` | Optional | The Visa Checkout Call ID retrieved from the SDK. | String getVisacheckoutCallId() | setVisacheckoutCallId(String visacheckoutCallId) |

## Example (as JSON)

```json
{
  "androidpay.token": "androidpay.token2",
  "masterpass.transactionId": "masterpass.transactionId2",
  "payment.token": "payment.token4",
  "paywithgoogle.token": "paywithgoogle.token0",
  "samsungpay.token": "samsungpay.token0"
}
```

