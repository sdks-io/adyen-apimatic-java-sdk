
# Donation Campaigns Request

## Structure

`DonationCampaignsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Currency` | `String` | Required | The three-character [ISO currency code](https://docs.adyen.com/development-resources/currency-codes/). | String getCurrency() | setCurrency(String currency) |
| `Locale` | `String` | Optional | Locale on the shopper interaction device. | String getLocale() | setLocale(String locale) |
| `MerchantAccount` | `String` | Required | Your merchant account identifier. | String getMerchantAccount() | setMerchantAccount(String merchantAccount) |

## Example (as JSON)

```json
{
  "currency": "currency0",
  "locale": "locale8",
  "merchantAccount": "merchantAccount8"
}
```

