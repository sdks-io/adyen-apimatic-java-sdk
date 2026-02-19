
# Visa Checkout

*This model accepts additional fields of type Object.*

## Structure

`VisaCheckout`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `FundingSource` | [`FundingSource`](../../doc/models/funding-source.md) | Optional | The funding source that should be used when multiple sources are available. For Brazilian combo cards, by default the funding source is credit. To use debit, set this value to **debit**. | FundingSource getFundingSource() | setFundingSource(FundingSource fundingSource) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `Type` | [`Type49`](../../doc/models/type-49.md) | Optional | **visacheckout**<br><br>**Default**: `Type49.VISACHECKOUT` | Type49 getType() | setType(Type49 type) |
| `VisaCheckoutCallId` | `String` | Required | The Visa Click to Pay Call ID value. When your shopper selects a payment and/or a shipping address from Visa Click to Pay, you will receive a Visa Click to Pay Call ID. | String getVisaCheckoutCallId() | setVisaCheckoutCallId(String visaCheckoutCallId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "type": "visacheckout",
  "visaCheckoutCallId": "visaCheckoutCallId0",
  "checkoutAttemptId": "checkoutAttemptId8",
  "fundingSource": "credit",
  "sdkData": "sdkData8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

