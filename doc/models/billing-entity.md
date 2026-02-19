
# Billing Entity

## Structure

`BillingEntity`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Address` | [`Address11`](../../doc/models/address-11.md) | Optional | The address details of the billing entity. | Address11 getAddress() | setAddress(Address11 address) |
| `Email` | `String` | Optional | The email address of the billing entity. | String getEmail() | setEmail(String email) |
| `Id` | `String` | Optional | The unique identifier of the billing entity, for use as `billingEntityId` when creating an order. | String getId() | setId(String id) |
| `Name` | `String` | Optional | The unique name of the billing entity. | String getName() | setName(String name) |
| `TaxId` | `String` | Optional | The tax number of the billing entity. | String getTaxId() | setTaxId(String taxId) |

## Example (as JSON)

```json
{
  "address": {
    "city": "city6",
    "companyName": "companyName8",
    "country": "country0",
    "postalCode": "postalCode8",
    "stateOrProvince": "stateOrProvince4"
  },
  "email": "email6",
  "id": "id0",
  "name": "name0",
  "taxId": "taxId6"
}
```

