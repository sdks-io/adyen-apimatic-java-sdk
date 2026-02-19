
# Local Shopper Statement

## Structure

`LocalShopperStatement`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Script` | `String` | Required | The character set of the local shopper statement.<br><br>Possible values: **ja-Hani**, **ja-Kana**. | String getScript() | setScript(String script) |
| `Value` | `String` | Required | The text of the local shopper statement in the specified character set. | String getValue() | setValue(String value) |

## Example (as JSON)

```json
{
  "script": "script0",
  "value": "value2"
}
```

