
# Create Allowed Origin Request

## Structure

`CreateAllowedOriginRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Links` | [`Links2`](../../doc/models/links-2.md) | Optional | References to resources linked to the allowed origin. | Links2 getLinks() | setLinks(Links2 links) |
| `Domain` | `String` | Required | Domain of the allowed origin. | String getDomain() | setDomain(String domain) |
| `Id` | `String` | Optional | Unique identifier of the allowed origin. | String getId() | setId(String id) |

## Example (as JSON)

```json
{
  "domain": "https://adyen.com",
  "_links": {
    "self": {
      "href": "href0"
    }
  },
  "id": "id8"
}
```

