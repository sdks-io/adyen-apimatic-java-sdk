
# Contact 1

The contact details for the shipping location.

## Structure

`Contact1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Email` | `String` | Optional | The individual's email address. | String getEmail() | setEmail(String email) |
| `FirstName` | `String` | Optional | The individual's first name. | String getFirstName() | setFirstName(String firstName) |
| `Infix` | `String` | Optional | The infix in the individual's name, if any. | String getInfix() | setInfix(String infix) |
| `LastName` | `String` | Optional | The individual's last name. | String getLastName() | setLastName(String lastName) |
| `PhoneNumber` | `String` | Optional | The individual's phone number, specified as 10-14 digits with an optional `+` prefix. | String getPhoneNumber() | setPhoneNumber(String phoneNumber) |

## Example (as JSON)

```json
{
  "email": "email4",
  "firstName": "firstName2",
  "infix": "infix6",
  "lastName": "lastName6",
  "phoneNumber": "phoneNumber2"
}
```

