
# Update Company User Request

## Structure

`UpdateCompanyUserRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountGroups` | `List<String>` | Optional | The list of [account groups](https://docs.adyen.com/account/account-structure#account-groups) associated with this user. | List<String> getAccountGroups() | setAccountGroups(List<String> accountGroups) |
| `Active` | `Boolean` | Optional | Indicates whether this user is active. | Boolean getActive() | setActive(Boolean active) |
| `AssociatedMerchantAccounts` | `List<String>` | Optional | The list of [merchant accounts](https://docs.adyen.com/account/account-structure#merchant-accounts) to associate the user with. | List<String> getAssociatedMerchantAccounts() | setAssociatedMerchantAccounts(List<String> associatedMerchantAccounts) |
| `Email` | `String` | Optional | The email address of the user. | String getEmail() | setEmail(String email) |
| `LoginMethod` | `String` | Optional | The requested login method for the user. To use SSO, you must already have SSO configured with Adyen before creating the user.<br><br>Possible values: **Username & account**, **Email**, or **SSO** | String getLoginMethod() | setLoginMethod(String loginMethod) |
| `Name` | [`Name22`](../../doc/models/name-22.md) | Optional | The user's full name. | Name22 getName() | setName(Name22 name) |
| `Roles` | `List<String>` | Optional | The list of [roles](https://docs.adyen.com/account/user-roles) for this user. | List<String> getRoles() | setRoles(List<String> roles) |
| `TimeZoneCode` | `String` | Optional | The [tz database name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) of the time zone of the user. For example, **Europe/Amsterdam**. | String getTimeZoneCode() | setTimeZoneCode(String timeZoneCode) |

## Example (as JSON)

```json
{
  "accountGroups": [
    "accountGroups3",
    "accountGroups4",
    "accountGroups5"
  ],
  "active": false,
  "associatedMerchantAccounts": [
    "associatedMerchantAccounts6"
  ],
  "email": "email0",
  "loginMethod": "loginMethod8"
}
```

