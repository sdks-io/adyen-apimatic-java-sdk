
# Payment Method

## Structure

`PaymentMethod`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Apps` | [`List<PaymentMethodUpiApps>`](../../doc/models/payment-method-upi-apps.md) | Optional | A list of apps for this payment method. | List<PaymentMethodUpiApps> getApps() | setApps(List<PaymentMethodUpiApps> apps) |
| `Brand` | `String` | Optional | Brand for the selected gift card. For example: plastix, hmclub. | String getBrand() | setBrand(String brand) |
| `Brands` | `List<String>` | Optional | List of possible brands. For example: visa, mc. | List<String> getBrands() | setBrands(List<String> brands) |
| `Configuration` | `Map<String, String>` | Optional | The configuration of the payment method. | Map<String, String> getConfiguration() | setConfiguration(Map<String, String> configuration) |
| `FundingSource` | [`FundingSource9`](../../doc/models/funding-source-9.md) | Optional | The funding source of the payment method. | FundingSource9 getFundingSource() | setFundingSource(FundingSource9 fundingSource) |
| `Group` | [`PaymentMethodGroup2`](../../doc/models/payment-method-group-2.md) | Optional | The group where this payment method belongs to. | PaymentMethodGroup2 getGroup() | setGroup(PaymentMethodGroup2 group) |
| `InputDetails` | [`List<InputDetail>`](../../doc/models/input-detail.md) | Optional | All input details to be provided to complete the payment with this payment method. | List<InputDetail> getInputDetails() | setInputDetails(List<InputDetail> inputDetails) |
| `Issuers` | [`List<PaymentMethodIssuer>`](../../doc/models/payment-method-issuer.md) | Optional | A list of issuers for this payment method. | List<PaymentMethodIssuer> getIssuers() | setIssuers(List<PaymentMethodIssuer> issuers) |
| `Name` | `String` | Optional | The displayable name of this payment method. | String getName() | setName(String name) |
| `Promoted` | `Boolean` | Optional | Indicates whether this payment method should be promoted or not. | Boolean getPromoted() | setPromoted(Boolean promoted) |
| `Type` | `String` | Optional | The unique payment method code. | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "apps": [
    {
      "id": "id6",
      "name": "name6"
    },
    {
      "id": "id6",
      "name": "name6"
    },
    {
      "id": "id6",
      "name": "name6"
    }
  ],
  "brand": "brand8",
  "brands": [
    "brands5",
    "brands6"
  ],
  "configuration": {
    "key0": "configuration0"
  },
  "fundingSource": "credit"
}
```

