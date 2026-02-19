
# Checkout Network Token Option

## Structure

`CheckoutNetworkTokenOption`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `IncludeCryptogram` | `Boolean` | Optional | Set to **true** to enable forwarding network token cryptograms. | Boolean getIncludeCryptogram() | setIncludeCryptogram(Boolean includeCryptogram) |
| `UseNetworkToken` | `Boolean` | Optional | Set to **true** to forward the network token for a card. | Boolean getUseNetworkToken() | setUseNetworkToken(Boolean useNetworkToken) |

## Example (as JSON)

```json
{
  "includeCryptogram": false,
  "useNetworkToken": false
}
```

