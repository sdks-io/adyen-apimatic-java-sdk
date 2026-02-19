
# Card Details Response

## Structure

`CardDetailsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Brands` | [`List<CardBrandDetails>`](../../doc/models/card-brand-details.md) | Optional | The list of brands identified for the card. | List<CardBrandDetails> getBrands() | setBrands(List<CardBrandDetails> brands) |
| `FundingSource` | `String` | Optional | The funding source of the card, for example **DEBIT**, **CREDIT**, or **PREPAID**. | String getFundingSource() | setFundingSource(String fundingSource) |
| `IsCardCommercial` | `Boolean` | Optional | Indicates if this is a commercial card or a consumer card. If **true**, it is a commercial card. If **false**, it is a consumer card. | Boolean getIsCardCommercial() | setIsCardCommercial(Boolean isCardCommercial) |
| `IssuingCountryCode` | `String` | Optional | The two-letter country code  of the country where the card was issued. | String getIssuingCountryCode() | setIssuingCountryCode(String issuingCountryCode) |

## Example (as JSON)

```json
{
  "brands": [
    {
      "supported": false,
      "type": "type6"
    },
    {
      "supported": false,
      "type": "type6"
    },
    {
      "supported": false,
      "type": "type6"
    }
  ],
  "fundingSource": "fundingSource4",
  "isCardCommercial": false,
  "issuingCountryCode": "issuingCountryCode4"
}
```

