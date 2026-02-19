
# Name

The user's full name.

Allowed length: 1—80 characters., The user's full name.

## Structure

`Name`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FirstName` | `String` | Required | The first name.<br><br>**Constraints**: *Maximum Length*: `80` | String getFirstName() | setFirstName(String firstName) |
| `LastName` | `String` | Required | The last name.<br><br>**Constraints**: *Maximum Length*: `80` | String getLastName() | setLastName(String lastName) |

## Example (as JSON)

```json
{
  "firstName": "firstName4",
  "lastName": "lastName4"
}
```

