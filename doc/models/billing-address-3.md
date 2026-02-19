
# Billing Address 3

The address where to send the invoice.

> The `billingAddress` object is required in the following scenarios. Include all of the fields within this object.
> 
> * For 3D Secure 2 transactions in all browser-based and mobile implementations.
> * For cross-border payouts to and from Canada.

## Structure

`BillingAddress3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `City` | `String` | Required | The name of the city. Maximum length: 3000 characters.<br><br>**Constraints**: *Maximum Length*: `3000` | String getCity() | setCity(String city) |
| `Country` | `String` | Required | The two-character ISO-3166-1 alpha-2 country code. For example, **US**.<br><br>> If you don't know the country or are not collecting the country from the shopper, provide `country` as `ZZ`. | String getCountry() | setCountry(String country) |
| `HouseNumberOrName` | `String` | Required | The number or name of the house. Maximum length: 3000 characters.<br><br>**Constraints**: *Maximum Length*: `3000` | String getHouseNumberOrName() | setHouseNumberOrName(String houseNumberOrName) |
| `PostalCode` | `String` | Required | A maximum of five digits for an address in the US, or a maximum of ten characters for an address in all other countries. | String getPostalCode() | setPostalCode(String postalCode) |
| `StateOrProvince` | `String` | Optional | The two-character ISO 3166-2 state or province code. For example, **CA** in the US or **ON** in Canada.<br><br>> Required for the US and Canada.<br><br>**Constraints**: *Maximum Length*: `1000` | String getStateOrProvince() | setStateOrProvince(String stateOrProvince) |
| `Street` | `String` | Required | The name of the street. Maximum length: 3000 characters.<br><br>> The house number should not be included in this field; it should be separately provided via `houseNumberOrName`.<br><br>**Constraints**: *Maximum Length*: `3000` | String getStreet() | setStreet(String street) |

## Example (as JSON)

```json
{
  "city": "city2",
  "country": "country2",
  "houseNumberOrName": "houseNumberOrName6",
  "postalCode": "postalCode0",
  "stateOrProvince": "stateOrProvince6",
  "street": "street8"
}
```

