
# Additional Data Sub Merchant

## Structure

`AdditionalDataSubMerchant`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SubMerchantNumberOfSubSellers` | `String` | Optional | Required for transactions performed by registered payment facilitators. Indicates the number of sub-merchants contained in the request. For example, **3**. | String getSubMerchantNumberOfSubSellers() | setSubMerchantNumberOfSubSellers(String subMerchantNumberOfSubSellers) |
| `SubMerchantSubSellerSubSellerNrCity` | `String` | Optional | Required for transactions performed by registered payment facilitators. The city of the sub-merchant's address.<br><br>* Format: Alphanumeric<br>* Maximum length: 13 characters | String getSubMerchantSubSellerSubSellerNrCity() | setSubMerchantSubSellerSubSellerNrCity(String subMerchantSubSellerSubSellerNrCity) |
| `SubMerchantSubSellerSubSellerNrCountry` | `String` | Optional | Required for transactions performed by registered payment facilitators. The three-letter country code of the sub-merchant's address. For example, **BRA** for Brazil.<br><br>* Format: [ISO 3166-1 alpha-3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3)<br>* Fixed length: 3 characters | String getSubMerchantSubSellerSubSellerNrCountry() | setSubMerchantSubSellerSubSellerNrCountry(String subMerchantSubSellerSubSellerNrCountry) |
| `SubMerchantSubSellerSubSellerNrEmail` | `String` | Optional | Required for transactions performed by registered payment facilitators. The email address of the sub-merchant.<br><br>* Format: Alphanumeric<br>* Maximum length: 40 characters | String getSubMerchantSubSellerSubSellerNrEmail() | setSubMerchantSubSellerSubSellerNrEmail(String subMerchantSubSellerSubSellerNrEmail) |
| `SubMerchantSubSellerSubSellerNrId` | `String` | Optional | Required for transactions performed by registered payment facilitators. A unique identifier that you create for the sub-merchant, used by schemes to identify the sub-merchant.<br><br>* Format: Alphanumeric<br>* Maximum length: 15 characters | String getSubMerchantSubSellerSubSellerNrId() | setSubMerchantSubSellerSubSellerNrId(String subMerchantSubSellerSubSellerNrId) |
| `SubMerchantSubSellerSubSellerNrMcc` | `String` | Optional | Required for transactions performed by registered payment facilitators. The sub-merchant's 4-digit Merchant Category Code (MCC).<br><br>* Format: Numeric<br>* Fixed length: 4 digits | String getSubMerchantSubSellerSubSellerNrMcc() | setSubMerchantSubSellerSubSellerNrMcc(String subMerchantSubSellerSubSellerNrMcc) |
| `SubMerchantSubSellerSubSellerNrName` | `String` | Optional | Required for transactions performed by registered payment facilitators. The name of the sub-merchant. Based on scheme specifications, this value will overwrite the shopper statement  that will appear in the card statement.<br>Exception: for acquirers in Brazil, this value does not overwrite the shopper statement.<br><br>* Format: Alphanumeric<br>* Maximum length: 22 characters | String getSubMerchantSubSellerSubSellerNrName() | setSubMerchantSubSellerSubSellerNrName(String subMerchantSubSellerSubSellerNrName) |
| `SubMerchantSubSellerSubSellerNrPhoneNumber` | `String` | Optional | Required for transactions performed by registered payment facilitators. The phone number of the sub-merchant.<br><br>* Format: Alphanumeric and special characters<br>* Maximum length: 20 characters | String getSubMerchantSubSellerSubSellerNrPhoneNumber() | setSubMerchantSubSellerSubSellerNrPhoneNumber(String subMerchantSubSellerSubSellerNrPhoneNumber) |
| `SubMerchantSubSellerSubSellerNrPostalCode` | `String` | Optional | Required for transactions performed by registered payment facilitators. The postal code of the sub-merchant's address, without dashes.<br><br>* Format: Numeric<br>* Fixed length: 8 digits | String getSubMerchantSubSellerSubSellerNrPostalCode() | setSubMerchantSubSellerSubSellerNrPostalCode(String subMerchantSubSellerSubSellerNrPostalCode) |
| `SubMerchantSubSellerSubSellerNrState` | `String` | Optional | Required for transactions performed by registered payment facilitators. The state code of the sub-merchant's address, if applicable to the country.<br><br>* Format: Alphanumeric<br>* Maximum length: 2 characters | String getSubMerchantSubSellerSubSellerNrState() | setSubMerchantSubSellerSubSellerNrState(String subMerchantSubSellerSubSellerNrState) |
| `SubMerchantSubSellerSubSellerNrStreet` | `String` | Optional | Required for transactions performed by registered payment facilitators. The street name and house number of the sub-merchant's address.<br><br>* Format: Alphanumeric<br>* Maximum length: 60 characters | String getSubMerchantSubSellerSubSellerNrStreet() | setSubMerchantSubSellerSubSellerNrStreet(String subMerchantSubSellerSubSellerNrStreet) |
| `SubMerchantSubSellerSubSellerNrTaxId` | `String` | Optional | Required for transactions performed by registered payment facilitators. The tax ID of the sub-merchant.<br><br>* Format: Numeric<br>* Fixed length: 11 digits for the CPF or 14 digits for the CNPJ | String getSubMerchantSubSellerSubSellerNrTaxId() | setSubMerchantSubSellerSubSellerNrTaxId(String subMerchantSubSellerSubSellerNrTaxId) |

## Example (as JSON)

```json
{
  "subMerchant.numberOfSubSellers": "subMerchant.numberOfSubSellers6",
  "subMerchant.subSeller[subSellerNr].city": "subMerchant.subSeller[subSellerNr].city0",
  "subMerchant.subSeller[subSellerNr].country": "subMerchant.subSeller[subSellerNr].country4",
  "subMerchant.subSeller[subSellerNr].email": "subMerchant.subSeller[subSellerNr].email6",
  "subMerchant.subSeller[subSellerNr].id": "subMerchant.subSeller[subSellerNr].id8"
}
```

