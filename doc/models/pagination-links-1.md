
# Pagination Links 1

Pagination references.

## Structure

`PaginationLinks1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `First` | [`LinksElement9`](../../doc/models/links-element-9.md) | Required | The first page. | LinksElement9 getFirst() | setFirst(LinksElement9 first) |
| `Last` | [`LinksElement10`](../../doc/models/links-element-10.md) | Required | The last page. | LinksElement10 getLast() | setLast(LinksElement10 last) |
| `Next` | [`LinksElement11`](../../doc/models/links-element-11.md) | Optional | The next page. Only present if there is a next page. | LinksElement11 getNext() | setNext(LinksElement11 next) |
| `Prev` | [`LinksElement12`](../../doc/models/links-element-12.md) | Optional | The previous page. Only present if there is a previous page. | LinksElement12 getPrev() | setPrev(LinksElement12 prev) |
| `Self` | [`LinksElement13`](../../doc/models/links-element-13.md) | Required | The current page. | LinksElement13 getSelf() | setSelf(LinksElement13 self) |

## Example (as JSON)

```json
{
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
}
```

