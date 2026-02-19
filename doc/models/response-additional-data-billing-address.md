
# Response Additional Data Billing Address

## Structure

`ResponseAdditionalDataBillingAddress`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BillingAddressCity` | `String` | Optional | The billing address city passed in the payment request. | String getBillingAddressCity() | setBillingAddressCity(String billingAddressCity) |
| `BillingAddressCountry` | `String` | Optional | The billing address country passed in the payment request.<br><br>Example: NL | String getBillingAddressCountry() | setBillingAddressCountry(String billingAddressCountry) |
| `BillingAddressHouseNumberOrName` | `String` | Optional | The billing address house number or name passed in the payment request. | String getBillingAddressHouseNumberOrName() | setBillingAddressHouseNumberOrName(String billingAddressHouseNumberOrName) |
| `BillingAddressPostalCode` | `String` | Optional | The billing address postal code passed in the payment request.<br><br>Example: 1011 DJ | String getBillingAddressPostalCode() | setBillingAddressPostalCode(String billingAddressPostalCode) |
| `BillingAddressStateOrProvince` | `String` | Optional | The billing address state or province passed in the payment request.<br><br>Example: NH | String getBillingAddressStateOrProvince() | setBillingAddressStateOrProvince(String billingAddressStateOrProvince) |
| `BillingAddressStreet` | `String` | Optional | The billing address street passed in the payment request. | String getBillingAddressStreet() | setBillingAddressStreet(String billingAddressStreet) |

## Example (as JSON)

```json
{
  "billingAddress.city": "billingAddress.city8",
  "billingAddress.country": "billingAddress.country2",
  "billingAddress.houseNumberOrName": "billingAddress.houseNumberOrName6",
  "billingAddress.postalCode": "billingAddress.postalCode4",
  "billingAddress.stateOrProvince": "billingAddress.stateOrProvince4"
}
```

