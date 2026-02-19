
# Google Pay 2

## Structure

`GooglePay2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `FundingSource` | [`FundingSource`](../../doc/models/funding-source.md) | Optional | The funding source that should be used when multiple sources are available. For Brazilian combo cards, by default the funding source is credit. To use debit, set this value to **debit**. | FundingSource getFundingSource() | setFundingSource(FundingSource fundingSource) |
| `GooglePayCardNetwork` | `String` | Optional | The selected payment card network. | String getGooglePayCardNetwork() | setGooglePayCardNetwork(String googlePayCardNetwork) |
| `GooglePayToken` | `String` | Required | The `token` that you obtained from the [Google Pay API](https://developers.google.com/pay/api/web/reference/response-objects#PaymentData) `PaymentData` response.<br><br>**Constraints**: *Maximum Length*: `10000` | String getGooglePayToken() | setGooglePayToken(String googlePayToken) |
| `RecurringDetailReference` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token. | String getRecurringDetailReference() | setRecurringDetailReference(String recurringDetailReference) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `StoredPaymentMethodId` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token.<br><br>**Constraints**: *Maximum Length*: `64` | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |
| `ThreeDs2SdkVersion` | `String` | Optional | Required for mobile integrations. Version of the 3D Secure 2 mobile SDK.<br><br>**Constraints**: *Maximum Length*: `12` | String getThreeDs2SdkVersion() | setThreeDs2SdkVersion(String threeDs2SdkVersion) |
| `Type` | [`Type20`](../../doc/models/type-20.md) | Optional | **googlepay**, **paywithgoogle**<br><br>**Default**: `Type20.GOOGLEPAY` | Type20 getType() | setType(Type20 type) |

## Example (as JSON)

```json
{
  "googlePayToken": "googlePayToken6",
  "type": "googlepay",
  "checkoutAttemptId": "checkoutAttemptId0",
  "fundingSource": "credit",
  "googlePayCardNetwork": "googlePayCardNetwork0",
  "recurringDetailReference": "recurringDetailReference4",
  "sdkData": "sdkData6"
}
```

