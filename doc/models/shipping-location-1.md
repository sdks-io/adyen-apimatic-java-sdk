
# Shipping Location 1

The details of the location where the order is shipped to.

## Structure

`ShippingLocation1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Address` | [`Address21`](../../doc/models/address-21.md) | Optional | The address details of the shipping location. | Address21 getAddress() | setAddress(Address21 address) |
| `Contact` | [`Contact1`](../../doc/models/contact-1.md) | Optional | The contact details for the shipping location. | Contact1 getContact() | setContact(Contact1 contact) |
| `Id` | `String` | Optional | The unique identifier of the shipping location, for use as `shippingLocationId` when creating an order. | String getId() | setId(String id) |
| `Name` | `String` | Optional | The unique name of the shipping location. | String getName() | setName(String name) |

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
  "contact": {
    "email": "email4",
    "firstName": "firstName2",
    "infix": "infix6",
    "lastName": "lastName6",
    "phoneNumber": "phoneNumber2"
  },
  "id": "id6",
  "name": "name6"
}
```

