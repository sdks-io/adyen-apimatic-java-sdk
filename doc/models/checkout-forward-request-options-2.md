
# Checkout Forward Request Options 2

The customizations that can be applied when making a forward request.

## Structure

`CheckoutForwardRequestOptions2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountUpdate` | `Boolean` | Optional | Whether to check for a card account update (true) or not (false) | Boolean getAccountUpdate() | setAccountUpdate(Boolean accountUpdate) |
| `DryRun` | `Boolean` | Optional | Set to **true** to receive a copy of the request Adyen is making to the third party in the response. Any sensitive information will be masked in the response you receive. This functionality is only available in the test environment. | Boolean getDryRun() | setDryRun(Boolean dryRun) |
| `NetworkToken` | [`CheckoutNetworkTokenOption2`](../../doc/models/checkout-network-token-option-2.md) | Optional | The object that contains the details for forwarding a network token. | CheckoutNetworkTokenOption2 getNetworkToken() | setNetworkToken(CheckoutNetworkTokenOption2 networkToken) |
| `NetworkTxReferencePaths` | `List<String>` | Optional | Set in tokenize:true case when forwarding PAN. Addresses to the possible location(s) of networkTxReference in the incoming 3rd party response | List<String> getNetworkTxReferencePaths() | setNetworkTxReferencePaths(List<String> networkTxReferencePaths) |
| `Tokenize` | `Boolean` | Optional | Set to **true**, the payment details are [tokenized](https://docs.adyen.com/online-payments/tokenization). | Boolean getTokenize() | setTokenize(Boolean tokenize) |

## Example (as JSON)

```json
{
  "accountUpdate": false,
  "dryRun": false,
  "networkToken": {
    "includeCryptogram": false,
    "useNetworkToken": false
  },
  "networkTxReferencePaths": [
    "networkTxReferencePaths3",
    "networkTxReferencePaths4"
  ],
  "tokenize": false
}
```

