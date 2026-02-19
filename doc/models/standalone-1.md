
# Standalone 1

Settings for [standalone](https://docs.adyen.com/point-of-sale/standalone/standalone-build/set-up-standalone#set-up-standalone-using-an-api-call) features.

## Structure

`Standalone1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrencyCode` | `String` | Optional | The default currency of the standalone payment terminal as an [ISO 4217](https://en.wikipedia.org/wiki/ISO_4217) currency code.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | String getCurrencyCode() | setCurrencyCode(String currencyCode) |
| `EnableGratuities` | `Boolean` | Optional | Indicates whether the tipping options specified in `gratuities` are enabled on the standalone terminal. | Boolean getEnableGratuities() | setEnableGratuities(Boolean enableGratuities) |
| `EnableStandalone` | `Boolean` | Optional | Enable standalone mode. | Boolean getEnableStandalone() | setEnableStandalone(Boolean enableStandalone) |

## Example (as JSON)

```json
{
  "currencyCode": "currencyCode0",
  "enableGratuities": false,
  "enableStandalone": false
}
```

