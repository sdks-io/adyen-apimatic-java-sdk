
# Donation Campaign

## Structure

`DonationCampaign`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amounts` | [`Amounts1`](../../doc/models/amounts-1.md) | Optional | The object that contains the fixed donation amounts that the shopper can select from. | Amounts1 getAmounts() | setAmounts(Amounts1 amounts) |
| `BannerUrl` | `String` | Optional | The URL for the banner of the nonprofit or campaign. | String getBannerUrl() | setBannerUrl(String bannerUrl) |
| `CampaignName` | `String` | Optional | The name of the donation campaign.. | String getCampaignName() | setCampaignName(String campaignName) |
| `CauseName` | `String` | Optional | The cause of the nonprofit. | String getCauseName() | setCauseName(String causeName) |
| `Donation` | [`Donation1`](../../doc/models/donation-1.md) | Optional | The object that contains the details of the donation. | Donation1 getDonation() | setDonation(Donation1 donation) |
| `Id` | `String` | Optional | The unique campaign ID of the donation campaign. | String getId() | setId(String id) |
| `LogoUrl` | `String` | Optional | The URL for the logo of the nonprofit. | String getLogoUrl() | setLogoUrl(String logoUrl) |
| `NonprofitDescription` | `String` | Optional | The description of the nonprofit. | String getNonprofitDescription() | setNonprofitDescription(String nonprofitDescription) |
| `NonprofitName` | `String` | Optional | The name of the nonprofit organization that receives the donation. | String getNonprofitName() | setNonprofitName(String nonprofitName) |
| `NonprofitUrl` | `String` | Optional | The website URL of the nonprofit. | String getNonprofitUrl() | setNonprofitUrl(String nonprofitUrl) |
| `TermsAndConditionsUrl` | `String` | Optional | The URL of the terms and conditions page of the nonprofit and the campaign. | String getTermsAndConditionsUrl() | setTermsAndConditionsUrl(String termsAndConditionsUrl) |

## Example (as JSON)

```json
{
  "amounts": {
    "currency": "currency6",
    "values": [
      48,
      49
    ]
  },
  "bannerUrl": "bannerUrl0",
  "campaignName": "campaignName2",
  "causeName": "causeName6",
  "donation": {
    "currency": "currency0",
    "donationType": "donationType2",
    "maxRoundupAmount": 114,
    "type": "type0",
    "values": [
      106,
      105,
      104
    ]
  }
}
```

