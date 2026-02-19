
# Store Location 1

The address of the store.

## Structure

`StoreLocation1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `City` | `String` | Optional | The name of the city. | String getCity() | setCity(String city) |
| `Country` | `String` | Required | The two-letter country code in [ISO_3166-1_alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) format. | String getCountry() | setCountry(String country) |
| `Line1` | `String` | Optional | The street address. | String getLine1() | setLine1(String line1) |
| `Line2` | `String` | Optional | Second address line. | String getLine2() | setLine2(String line2) |
| `Line3` | `String` | Optional | Third address line. | String getLine3() | setLine3(String line3) |
| `PostalCode` | `String` | Optional | The postal code. | String getPostalCode() | setPostalCode(String postalCode) |
| `StateOrProvince` | `String` | Optional | The state or province code as defined in [ISO 3166-2](https://www.iso.org/standard/72483.html). For example, **ON** for Ontario, Canada.<br><br>Required for the following countries:<br><br>- Australia<br>- Brazil<br>- Canada<br>- India<br>- Mexico<br>- New Zealand<br>- United States | String getStateOrProvince() | setStateOrProvince(String stateOrProvince) |

## Example (as JSON)

```json
{
  "city": "city0",
  "country": "country4",
  "line1": "line12",
  "line2": "line24",
  "line3": "line32",
  "postalCode": "postalCode8"
}
```

