
# Response Additional Data Network Tokens

## Structure

`ResponseAdditionalDataNetworkTokens`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `NetworkTokenAvailable` | `String` | Optional | Indicates whether a network token is available for the specified card. | String getNetworkTokenAvailable() | setNetworkTokenAvailable(String networkTokenAvailable) |
| `NetworkTokenBin` | `String` | Optional | The Bank Identification Number of a tokenized card, which is the first six digits of a card number. | String getNetworkTokenBin() | setNetworkTokenBin(String networkTokenBin) |
| `NetworkTokenTokenSummary` | `String` | Optional | The last four digits of a network token. | String getNetworkTokenTokenSummary() | setNetworkTokenTokenSummary(String networkTokenTokenSummary) |

## Example (as JSON)

```json
{
  "networkToken.available": "networkToken.available8",
  "networkToken.bin": "networkToken.bin0",
  "networkToken.tokenSummary": "networkToken.tokenSummary4"
}
```

