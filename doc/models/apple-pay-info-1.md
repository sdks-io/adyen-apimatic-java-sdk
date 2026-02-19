
# Apple Pay Info 1

Details to provide if `type` is **applepay**.

## Structure

`ApplePayInfo1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Domains` | `List<String>` | Required | The list of merchant domains. Maximum: 99 domains per request.<br><br>For more information, see [Apple Pay documentation](https://docs.adyen.com/payment-methods/apple-pay/web-drop-in?tab=adyen-certificate-live_1#going-live). | List<String> getDomains() | setDomains(List<String> domains) |

## Example (as JSON)

```json
{
  "domains": [
    "domains0",
    "domains1"
  ]
}
```

