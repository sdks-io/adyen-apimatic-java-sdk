
# List Company Response

## Structure

`ListCompanyResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Links` | [`PaginationLinks1`](../../doc/models/pagination-links-1.md) | Optional | Pagination references. | PaginationLinks1 getLinks() | setLinks(PaginationLinks1 links) |
| `Data` | [`List<Company2>`](../../doc/models/company-2.md) | Optional | The list of companies. | List<Company2> getData() | setData(List<Company2> data) |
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
        "apiCredentials": {
          "href": "href8"
        },
        "self": {
          "href": "href0"
        },
        "users": {
          "href": "href8"
        },
        "webhooks": {
          "href": "href8"
        }
      },
      "dataCenters": [
        {
          "livePrefix": "livePrefix4",
          "name": "name6"
        },
        {
          "livePrefix": "livePrefix4",
          "name": "name6"
        },
        {
          "livePrefix": "livePrefix4",
          "name": "name6"
        }
      ],
      "description": "description0",
      "id": "id0",
      "name": "name0"
    },
    {
      "_links": {
        "apiCredentials": {
          "href": "href8"
        },
        "self": {
          "href": "href0"
        },
        "users": {
          "href": "href8"
        },
        "webhooks": {
          "href": "href8"
        }
      },
      "dataCenters": [
        {
          "livePrefix": "livePrefix4",
          "name": "name6"
        },
        {
          "livePrefix": "livePrefix4",
          "name": "name6"
        },
        {
          "livePrefix": "livePrefix4",
          "name": "name6"
        }
      ],
      "description": "description0",
      "id": "id0",
      "name": "name0"
    }
  ],
  "itemsTotal": 112,
  "pagesTotal": 182
}
```

