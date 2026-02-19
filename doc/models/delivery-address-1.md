
# Delivery Address 1

The address where the purchased goods should be delivered.

## Structure

`DeliveryAddress1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `City` | `String` | Required | The name of the city. Maximum length: 3000 characters.<br><br>**Constraints**: *Maximum Length*: `3000` | String getCity() | setCity(String city) |
| `Country` | `String` | Required | The two-character ISO-3166-1 alpha-2 country code. For example, **US**.<br><br>> If you don't know the country or are not collecting the country from the shopper, provide `country` as `ZZ`. | String getCountry() | setCountry(String country) |
| `FirstName` | `String` | Optional | - | String getFirstName() | setFirstName(String firstName) |
| `HouseNumberOrName` | `String` | Required | The number or name of the house. Maximum length: 3000 characters.<br><br>**Constraints**: *Maximum Length*: `3000` | String getHouseNumberOrName() | setHouseNumberOrName(String houseNumberOrName) |
| `LastName` | `String` | Optional | - | String getLastName() | setLastName(String lastName) |
| `PostalCode` | `String` | Required | A maximum of five digits for an address in the US, or a maximum of ten characters for an address in all other countries. | String getPostalCode() | setPostalCode(String postalCode) |
| `StateOrProvince` | `String` | Optional | The two-character ISO 3166-2 state or province code. For example, **CA** in the US or **ON** in Canada.<br><br>> Required for the US and Canada.<br><br>**Constraints**: *Maximum Length*: `1000` | String getStateOrProvince() | setStateOrProvince(String stateOrProvince) |
| `Street` | `String` | Required | The name of the street. Maximum length: 3000 characters.<br><br>> The house number should not be included in this field; it should be separately provided via `houseNumberOrName`.<br><br>**Constraints**: *Maximum Length*: `3000` | String getStreet() | setStreet(String street) |

## Example (as JSON)

```json
{
  "city": "city0",
  "country": "country4",
  "firstName": "firstName4",
  "houseNumberOrName": "houseNumberOrName8",
  "lastName": "lastName4",
  "postalCode": "postalCode8",
  "stateOrProvince": "stateOrProvince8",
  "street": "street0"
}
```

