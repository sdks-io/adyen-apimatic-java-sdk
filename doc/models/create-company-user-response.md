
# Create Company User Response

## Structure

`CreateCompanyUserResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Links` | [`Links1`](../../doc/models/links-1.md) | Optional | References to resources connected with this user. | Links1 getLinks() | setLinks(Links1 links) |
| `AccountGroups` | `List<String>` | Optional | The list of [account groups](https://docs.adyen.com/account/account-structure#account-groups) associated with this user. | List<String> getAccountGroups() | setAccountGroups(List<String> accountGroups) |
| `Active` | `Boolean` | Optional | Indicates whether this user is active. | Boolean getActive() | setActive(Boolean active) |
| `Apps` | `List<String>` | Optional | Set of apps available to this user | List<String> getApps() | setApps(List<String> apps) |
| `AssociatedMerchantAccounts` | `List<String>` | Optional | The list of [merchant accounts](https://docs.adyen.com/account/account-structure#merchant-accounts) associated with this user. | List<String> getAssociatedMerchantAccounts() | setAssociatedMerchantAccounts(List<String> associatedMerchantAccounts) |
| `Email` | `String` | Required | The email address of the user. | String getEmail() | setEmail(String email) |
| `Id` | `String` | Required | The unique identifier of the user. | String getId() | setId(String id) |
| `Name` | [`Name`](../../doc/models/name.md) | Optional | The user's full name. | Name getName() | setName(Name name) |
| `Roles` | `List<String>` | Required | The list of [roles](https://docs.adyen.com/account/user-roles) for this user. | List<String> getRoles() | setRoles(List<String> roles) |
| `TimeZoneCode` | `String` | Required | The [tz database name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) of the time zone of the user. For example, **Europe/Amsterdam**. | String getTimeZoneCode() | setTimeZoneCode(String timeZoneCode) |
| `Username` | `String` | Required | The username for this user.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getUsername() | setUsername(String username) |

## Example (as JSON)

```json
{
  "_links": {
    "self": {
      "href": "href0"
    }
  },
  "accountGroups": [
    "accountGroups3",
    "accountGroups4",
    "accountGroups5"
  ],
  "active": false,
  "apps": [
    "apps0"
  ],
  "associatedMerchantAccounts": [
    "associatedMerchantAccounts6"
  ],
  "email": "email0",
  "id": "id6",
  "roles": [
    "roles0",
    "roles1",
    "roles2"
  ],
  "timeZoneCode": "timeZoneCode8",
  "username": "username4"
}
```

