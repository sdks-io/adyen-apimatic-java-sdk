
# Sdk Ephem Pub Key 1

The `sdkEphemPubKey` value as received from the 3D Secure 2 SDK.

## Structure

`SdkEphemPubKey1`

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
  "crv": "crv8",
  "kty": "kty8",
  "x": "x6",
  "y": "y4"
}
```

