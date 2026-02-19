
# Signature 1

Settings to skip signature, sign on display, or sign on receipt.

## Structure

`Signature1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AskSignatureOnScreen` | `Boolean` | Optional | If `skipSignature` is false, indicates whether the shopper should provide a signature on the display (**true**) or on the merchant receipt (**false**). | Boolean getAskSignatureOnScreen() | setAskSignatureOnScreen(Boolean askSignatureOnScreen) |
| `DeviceName` | `String` | Optional | Name that identifies the terminal. | String getDeviceName() | setDeviceName(String deviceName) |
| `DeviceSlogan` | `String` | Optional | Slogan shown on the start screen of the device.<br><br>**Constraints**: *Maximum Length*: `50` | String getDeviceSlogan() | setDeviceSlogan(String deviceSlogan) |
| `SkipSignature` | `Boolean` | Optional | Skip asking for a signature. This is possible because all global card schemes (American Express, Diners, Discover, JCB, MasterCard, VISA, and UnionPay) regard a signature as optional. | Boolean getSkipSignature() | setSkipSignature(Boolean skipSignature) |

## Example (as JSON)

```json
{
  "askSignatureOnScreen": false,
  "deviceName": "deviceName2",
  "deviceSlogan": "deviceSlogan0",
  "skipSignature": false
}
```

