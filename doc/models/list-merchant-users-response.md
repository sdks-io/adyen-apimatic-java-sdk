
# List Merchant Users Response

## Structure

`ListMerchantUsersResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Links` | [`PaginationLinks1`](../../doc/models/pagination-links-1.md) | Optional | Pagination references. | PaginationLinks1 getLinks() | setLinks(PaginationLinks1 links) |
| `Data` | [`List<User>`](../../doc/models/user.md) | Optional | The list of users. | List<User> getData() | setData(List<User> data) |
| `ItemsTotal` | `int` | Required | Total number of items. | int getItemsTotal() | setItemsTotal(int itemsTotal) |
| `PagesTotal` | `int` | Required | Total number of pages. | int getPagesTotal() | setPagesTotal(int pagesTotal) |

## Example (as JSON)

```json
{
  "_links": {
    "first": {
      "href": "href2"
    },
    "last": {
      "href": "href2"
    },
    "next": {
      "href": "href4"
    },
    "prev": {
      "href": "href8"
    },
    "self": {
      "href": "href0"
    }
  },
  "data": [
    {
      "_links": {
        "self": {
          "href": "href0"
        }
      },
      "accountGroups": [
        "accountGroups7"
      ],
      "active": false,
      "apps": [
        "apps4",
        "apps5",
        "apps6"
      ],
      "email": "email6",
      "id": "id0",
      "name": {
        "firstName": "firstName4",
        "lastName": "lastName4"
      },
      "roles": [
        "roles8"
      ],
      "timeZoneCode": "timeZoneCode2",
      "username": "username0"
    },
    {
      "_links": {
        "self": {
          "href": "href0"
        }
      },
      "accountGroups": [
        "accountGroups7"
      ],
      "active": false,
      "apps": [
        "apps4",
        "apps5",
        "apps6"
      ],
      "email": "email6",
      "id": "id0",
      "name": {
        "firstName": "firstName4",
        "lastName": "lastName4"
      },
      "roles": [
        "roles8"
      ],
      "timeZoneCode": "timeZoneCode2",
      "username": "username0"
    }
  ],
  "itemsTotal": 244,
  "pagesTotal": 206
}
```

