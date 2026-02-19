
# Address 21

The address details of the shipping location.

## Structure

`Address21`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `City` | `String` | Optional | The name of the city. | String getCity() | setCity(String city) |
| `CompanyName` | `String` | Optional | The name of the company. | String getCompanyName() | setCompanyName(String companyName) |
| `Country` | `String` | Optional | The two-letter country code, in [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) format. | String getCountry() | setCountry(String country) |
| `PostalCode` | `String` | Optional | The postal code. | String getPostalCode() | setPostalCode(String postalCode) |
| `StateOrProvince` | `String` | Optional | The state or province as defined in [ISO 3166-2](https://www.iso.org/standard/72483.html). For example, **ON** for Ontario, Canada.<br><br>Applicable for the following countries:<br><br>- Australia<br>- Brazil<br>- Canada<br>- India<br>- Mexico<br>- New Zealand<br>- United States | String getStateOrProvince() | setStateOrProvince(String stateOrProvince) |
| `StreetAddress` | `String` | Optional | The name of the street, and the house or building number. | String getStreetAddress() | setStreetAddress(String streetAddress) |
| `StreetAddress2` | `String` | Optional | Additional address details, if any. | String getStreetAddress2() | setStreetAddress2(String streetAddress2) |

## Example (as JSON)

```json
{
  "city": "city0",
  "companyName": "companyName2",
  "country": "country4",
  "postalCode": "postalCode8",
  "stateOrProvince": "stateOrProvince8"
}
```

