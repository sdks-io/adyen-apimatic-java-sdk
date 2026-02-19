
# Sdk Ephem Pub Key 3

The `sdkEphemPubKey` value as received from the 3D Secure 2 SDK.
Required for `deviceChannel` set to **app**.

## Structure

`SdkEphemPubKey3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Crv` | `String` | Optional | The `crv` value as received from the 3D Secure 2 SDK. | String getCrv() | setCrv(String crv) |
| `Kty` | `String` | Optional | The `kty` value as received from the 3D Secure 2 SDK. | String getKty() | setKty(String kty) |
| `X` | `String` | Optional | The `x` value as received from the 3D Secure 2 SDK. | String getX() | setX(String x) |
| `Y` | `String` | Optional | The `y` value as received from the 3D Secure 2 SDK. | String getY() | setY(String y) |

## Example (as JSON)

```json
{
  "crv": "crv2",
  "kty": "kty2",
  "x": "x0",
  "y": "y8"
}
```

