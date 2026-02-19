
# Browser Info

## Structure

`BrowserInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AcceptHeader` | `String` | Required | The accept header value of the shopper's browser. | String getAcceptHeader() | setAcceptHeader(String acceptHeader) |
| `ColorDepth` | `int` | Required | The color depth of the shopper's browser in bits per pixel. This should be obtained by using the browser's `screen.colorDepth` property. Accepted values: 1, 4, 8, 15, 16, 24, 30, 32 or 48 bit color depth. | int getColorDepth() | setColorDepth(int colorDepth) |
| `JavaEnabled` | `boolean` | Required | Boolean value indicating if the shopper's browser is able to execute Java. | boolean getJavaEnabled() | setJavaEnabled(boolean javaEnabled) |
| `JavaScriptEnabled` | `Boolean` | Optional | Boolean value indicating if the shopper's browser is able to execute JavaScript. A default 'true' value is assumed if the field is not present.<br><br>**Default**: `true` | Boolean getJavaScriptEnabled() | setJavaScriptEnabled(Boolean javaScriptEnabled) |
| `Language` | `String` | Required | The `navigator.language` value of the shopper's browser (as defined in IETF BCP 47). | String getLanguage() | setLanguage(String language) |
| `ScreenHeight` | `int` | Required | The total height of the shopper's device screen in pixels. | int getScreenHeight() | setScreenHeight(int screenHeight) |
| `ScreenWidth` | `int` | Required | The total width of the shopper's device screen in pixels. | int getScreenWidth() | setScreenWidth(int screenWidth) |
| `TimeZoneOffset` | `int` | Required | Time difference between UTC time and the shopper's browser local time, in minutes. | int getTimeZoneOffset() | setTimeZoneOffset(int timeZoneOffset) |
| `UserAgent` | `String` | Required | The user agent value of the shopper's browser. | String getUserAgent() | setUserAgent(String userAgent) |

## Example (as JSON)

```json
{
  "acceptHeader": "acceptHeader0",
  "colorDepth": 240,
  "javaEnabled": false,
  "javaScriptEnabled": true,
  "language": "language4",
  "screenHeight": 10,
  "screenWidth": 246,
  "timeZoneOffset": 42,
  "userAgent": "userAgent8"
}
```

