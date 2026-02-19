
# Notification Url 2

The list of local and public URLs to send display notifications to when using Terminal API.

## Structure

`NotificationUrl2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `LocalUrls` | [`List<Url>`](../../doc/models/url.md) | Optional | One or more local URLs to send notifications to when using Terminal API. | List<Url> getLocalUrls() | setLocalUrls(List<Url> localUrls) |
| `PublicUrls` | [`List<Url>`](../../doc/models/url.md) | Optional | One or more public URLs to send notifications to when using Terminal API. | List<Url> getPublicUrls() | setPublicUrls(List<Url> publicUrls) |

## Example (as JSON)

```json
{
  "localUrls": [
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
  "publicUrls": [
    {
      "encrypted": false,
      "password": "password6",
      "url": "url6",
      "username": "username2"
    }
  ]
}
```

