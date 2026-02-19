
# Additional Data Risk Standalone

## Structure

`AdditionalDataRiskStandalone`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PayPalCountryCode` | `String` | Optional | Shopper's country of residence in the form of ISO standard 3166 2-character country codes. | String getPayPalCountryCode() | setPayPalCountryCode(String payPalCountryCode) |
| `PayPalEmailId` | `String` | Optional | Shopper's email. | String getPayPalEmailId() | setPayPalEmailId(String payPalEmailId) |
| `PayPalFirstName` | `String` | Optional | Shopper's first name. | String getPayPalFirstName() | setPayPalFirstName(String payPalFirstName) |
| `PayPalLastName` | `String` | Optional | Shopper's last name. | String getPayPalLastName() | setPayPalLastName(String payPalLastName) |
| `PayPalPayerId` | `String` | Optional | Unique PayPal Customer Account identification number. Character length and limitations: 13 single-byte alphanumeric characters. | String getPayPalPayerId() | setPayPalPayerId(String payPalPayerId) |
| `PayPalPhone` | `String` | Optional | Shopper's phone number. | String getPayPalPhone() | setPayPalPhone(String payPalPhone) |
| `PayPalProtectionEligibility` | `String` | Optional | Allowed values:<br><br>* **Eligible** — Merchant is protected by PayPal's Seller Protection Policy for Unauthorized Payments and Item Not Received.<br><br>* **PartiallyEligible** — Merchant is protected by PayPal's Seller Protection Policy for Item Not Received.<br><br>* **Ineligible** — Merchant is not protected under the Seller Protection Policy. | String getPayPalProtectionEligibility() | setPayPalProtectionEligibility(String payPalProtectionEligibility) |
| `PayPalTransactionId` | `String` | Optional | Unique transaction ID of the payment. | String getPayPalTransactionId() | setPayPalTransactionId(String payPalTransactionId) |
| `AvsResultRaw` | `String` | Optional | Raw AVS result received from the acquirer, where available. Example: D | String getAvsResultRaw() | setAvsResultRaw(String avsResultRaw) |
| `Bin` | `String` | Optional | The Bank Identification Number of a credit card, which is the first six digits of a card number. Required for [tokenized card request](https://docs.adyen.com/online-payments/tokenization). | String getBin() | setBin(String bin) |
| `CvcResultRaw` | `String` | Optional | Raw CVC result received from the acquirer, where available. Example: 1 | String getCvcResultRaw() | setCvcResultRaw(String cvcResultRaw) |
| `RiskToken` | `String` | Optional | Unique identifier or token for the shopper's card details. | String getRiskToken() | setRiskToken(String riskToken) |
| `ThreeDAuthenticated` | `String` | Optional | A Boolean value indicating whether 3DS authentication was completed on this payment. Example: true | String getThreeDAuthenticated() | setThreeDAuthenticated(String threeDAuthenticated) |
| `ThreeDOffered` | `String` | Optional | A Boolean value indicating whether 3DS was offered for this payment. Example: true | String getThreeDOffered() | setThreeDOffered(String threeDOffered) |
| `TokenDataType` | `String` | Optional | Required for PayPal payments only. The only supported value is: **paypal**. | String getTokenDataType() | setTokenDataType(String tokenDataType) |

## Example (as JSON)

```json
{
  "PayPal.CountryCode": "PayPal.CountryCode0",
  "PayPal.EmailId": "PayPal.EmailId0",
  "PayPal.FirstName": "PayPal.FirstName4",
  "PayPal.LastName": "PayPal.LastName0",
  "PayPal.PayerId": "PayPal.PayerId8"
}
```

