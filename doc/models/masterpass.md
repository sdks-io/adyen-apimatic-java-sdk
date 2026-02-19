
# Masterpass

## Structure

`Masterpass`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `FundingSource` | [`FundingSource`](../../doc/models/funding-source.md) | Optional | The funding source that should be used when multiple sources are available. For Brazilian combo cards, by default the funding source is credit. To use debit, set this value to **debit**. | FundingSource getFundingSource() | setFundingSource(FundingSource fundingSource) |
| `MasterpassTransactionId` | `String` | Required | The Masterpass transaction ID. | String getMasterpassTransactionId() | setMasterpassTransactionId(String masterpassTransactionId) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `Type` | [`Type30`](../../doc/models/type-30.md) | Optional | **masterpass**<br><br>**Default**: `Type30.MASTERPASS` | Type30 getType() | setType(Type30 type) |

## Example (as JSON)

```json
{
  "masterpassTransactionId": "masterpassTransactionId0",
  "type": "masterpass",
  "checkoutAttemptId": "checkoutAttemptId4",
  "fundingSource": "credit",
  "sdkData": "sdkData2"
}
```

