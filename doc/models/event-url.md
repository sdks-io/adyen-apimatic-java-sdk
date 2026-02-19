
# Event Url

## Structure

`EventUrl`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EventLocalUrls` | [`List<Url>`](../../doc/models/url.md) | Optional | One or more local URLs to send event notifications to when using Terminal API. | List<Url> getEventLocalUrls() | setEventLocalUrls(List<Url> eventLocalUrls) |
| `EventPublicUrls` | [`List<Url>`](../../doc/models/url.md) | Optional | One or more public URLs to send event notifications to when using Terminal API. | List<Url> getEventPublicUrls() | setEventPublicUrls(List<Url> eventPublicUrls) |

## Example (as JSON)

```json
{
  "eventLocalUrls": [
    {
      "encrypted": false,
      "password": "password4",
      "url": "url4",
      "username": "username0"
    },
    {
      "encrypted": false,
      "password": "password4",
      "url": "url4",
      "username": "username0"
    },
    {
      "encrypted": false,
      "password": "password4",
      "url": "url4",
      "username": "username0"
    }
  ],
  "eventPublicUrls": [
    {
      "encrypted": false,
      "password": "password8",
      "url": "url8",
      "username": "username4"
    },
    {
      "encrypted": false,
      "password": "password8",
      "url": "url8",
      "username": "username4"
    },
    {
      "encrypted": false,
      "password": "password8",
      "url": "url8",
      "username": "username4"
    }
  ]
}
```

