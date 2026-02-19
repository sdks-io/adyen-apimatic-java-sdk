
# Payment Completion Details 1

Use this collection to submit the details that were returned as a result of the `/payments` call.

## Structure

`PaymentCompletionDetails1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Md` | `String` | Optional | A payment session identifier returned by the card issuer.<br><br>**Constraints**: *Maximum Length*: `20000` | String getMd() | setMd(String md) |
| `PaReq` | `String` | Optional | (3D) Payment Authentication Request data for the card issuer.<br><br>**Constraints**: *Maximum Length*: `20000` | String getPaReq() | setPaReq(String paReq) |
| `PaRes` | `String` | Optional | (3D) Payment Authentication Response data by the card issuer.<br><br>**Constraints**: *Maximum Length*: `20000` | String getPaRes() | setPaRes(String paRes) |
| `AuthorizationToken` | `String` | Optional | - | String getAuthorizationToken() | setAuthorizationToken(String authorizationToken) |
| `BillingToken` | `String` | Optional | PayPal-generated token for recurring payments. | String getBillingToken() | setBillingToken(String billingToken) |
| `CupsecureplusSmscode` | `String` | Optional | The SMS verification code collected from the shopper. | String getCupsecureplusSmscode() | setCupsecureplusSmscode(String cupsecureplusSmscode) |
| `FacilitatorAccessToken` | `String` | Optional | PayPal-generated third party access token. | String getFacilitatorAccessToken() | setFacilitatorAccessToken(String facilitatorAccessToken) |
| `OneTimePasscode` | `String` | Optional | A random number sent to the mobile phone number of the shopper to verify the payment. | String getOneTimePasscode() | setOneTimePasscode(String oneTimePasscode) |
| `OrderId` | `String` | Optional | PayPal-assigned ID for the order. | String getOrderId() | setOrderId(String orderId) |
| `PayerId` | `String` | Optional | PayPal-assigned ID for the payer (shopper). | String getPayerId() | setPayerId(String payerId) |
| `Payload` | `String` | Optional | Payload appended to the `returnURL` as a result of the redirect.<br><br>**Constraints**: *Maximum Length*: `20000` | String getPayload() | setPayload(String payload) |
| `PaymentId` | `String` | Optional | PayPal-generated ID for the payment. | String getPaymentId() | setPaymentId(String paymentId) |
| `PaymentStatus` | `String` | Optional | Value passed from the WeChat MiniProgram `wx.requestPayment` **complete** callback. Possible values: any value starting with `requestPayment:`. | String getPaymentStatus() | setPaymentStatus(String paymentStatus) |
| `RedirectResult` | `String` | Optional | The result of the redirect as appended to the `returnURL`.<br><br>**Constraints**: *Maximum Length*: `20000` | String getRedirectResult() | setRedirectResult(String redirectResult) |
| `ResultCode` | `String` | Optional | Value you received from the WeChat Pay SDK. | String getResultCode() | setResultCode(String resultCode) |
| `ReturnUrlQueryString` | `String` | Optional | The query string as appended to the `returnURL` when using direct issuer links .<br><br>**Constraints**: *Maximum Length*: `20000` | String getReturnUrlQueryString() | setReturnUrlQueryString(String returnUrlQueryString) |
| `ThreeDsResult` | `String` | Optional | Base64-encoded string returned by the Component after the challenge flow. It contains the following parameters: `transStatus`, `authorisationToken`.<br><br>**Constraints**: *Maximum Length*: `50000` | String getThreeDsResult() | setThreeDsResult(String threeDsResult) |
| `Threeds2ChallengeResult` | `String` | Optional | Base64-encoded string returned by the Component after the challenge flow. It contains the following parameter: `transStatus`.<br><br>**Constraints**: *Maximum Length*: `50000` | String getThreeds2ChallengeResult() | setThreeds2ChallengeResult(String threeds2ChallengeResult) |
| `Threeds2Fingerprint` | `String` | Optional | Base64-encoded string returned by the Component after the challenge flow. It contains the following parameter: `threeDSCompInd`.<br><br>**Constraints**: *Maximum Length*: `100000` | String getThreeds2Fingerprint() | setThreeds2Fingerprint(String threeds2Fingerprint) |
| `VaultToken` | `String` | Optional | PayPalv2-generated token for recurring payments. | String getVaultToken() | setVaultToken(String vaultToken) |

## Example (as JSON)

```json
{
  "MD": "MD8",
  "PaReq": "PaReq4",
  "PaRes": "PaRes4",
  "authorization_token": "authorization_token8",
  "billingToken": "billingToken6"
}
```

