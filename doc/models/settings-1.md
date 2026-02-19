
# Settings 1

General Wi-Fi settings.

## Structure

`Settings1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Band` | `String` | Optional | The preferred Wi-Fi band, for use if the terminals support multiple bands. Possible values: All, 2.4GHz, 5GHz. | String getBand() | setBand(String band) |
| `Roaming` | `Boolean` | Optional | Indicates whether roaming is enabled on the terminals. | Boolean getRoaming() | setRoaming(Boolean roaming) |
| `Timeout` | `Integer` | Optional | The connection time-out in seconds. Minimum value: 0. | Integer getTimeout() | setTimeout(Integer timeout) |

## Example (as JSON)

```json
{
  "band": "band6",
  "roaming": false,
  "timeout": 230
}
```

