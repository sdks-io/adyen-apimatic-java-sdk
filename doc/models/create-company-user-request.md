
# Create Company User Request

## Structure

`CreateCompanyUserRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountGroups` | `List<String>` | Optional | The list of [account groups](https://docs.adyen.com/account/account-structure#account-groups) associated with this user. | List<String> getAccountGroups() | setAccountGroups(List<String> accountGroups) |
| `AssociatedMerchantAccounts` | `List<String>` | Optional | The list of [merchant accounts](https://docs.adyen.com/account/account-structure#merchant-accounts) associated with this user. | List<String> getAssociatedMerchantAccounts() | setAssociatedMerchantAccounts(List<String> associatedMerchantAccounts) |
| `Email` | `String` | Required | The email address of the user. | String getEmail() | setEmail(String email) |
| `LoginMethod` | `String` | Optional | The requested login method for the user. To use SSO, you must already have SSO configured with Adyen before creating the user.<br><br>Possible values: **Username & account**, **Email**, or **SSO** | String getLoginMethod() | setLoginMethod(String loginMethod) |
| `Name` | [`Name`](../../doc/models/name.md) | Required | The user's full name.<br><br>Allowed length: 1—80 characters. | Name getName() | setName(Name name) |
| `Roles` | `List<String>` | Optional | The list of [roles](https://docs.adyen.com/account/user-roles) for this user. | List<String> getRoles() | setRoles(List<String> roles) |
| `TimeZoneCode` | `String` | Optional | The [tz database name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) of the time zone of the user. For example, **Europe/Amsterdam**. | String getTimeZoneCode() | setTimeZoneCode(String timeZoneCode) |
| `Username` | `String` | Required | The user's email address that will be their username. Must be the same as the one in the `email` field.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getUsername() | setUsername(String username) |

## Example (as JSON)

```json
{
  "accountGroups": [
    "accountGroups7",
    "accountGroups8",
    "accountGroups9"
  ],
  "associatedMerchantAccounts": [
    "associatedMerchantAccounts2"
  ],
  "email": "email4",
  "loginMethod": "loginMethod4",
  "name": {
    "firstName": "firstName4",
    "lastName": "lastName4"
  },
  "roles": [
    "roles4",
    "roles5",
    "roles6"
  ],
  "timeZoneCode": "timeZoneCode4",
  "username": "username8"
}
```

