
# Apple Pay Session Request

## Structure

`ApplePaySessionRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DisplayName` | `String` | Required | This is the name that your shoppers will see in the Apple Pay interface.<br><br>The value returned as `configuration.merchantName` field from the [`/paymentMethods`](https://docs.adyen.com/api-explorer/#/CheckoutService/latest/post/paymentMethods) response.<br><br>**Constraints**: *Maximum Length*: `64` | String getDisplayName() | setDisplayName(String displayName) |
| `DomainName` | `String` | Required | The domain name you provided when you added Apple Pay in your Customer Area.<br><br>This must match the `window.location.hostname` of the web shop. | String getDomainName() | setDomainName(String domainName) |
| `MerchantIdentifier` | `String` | Required | Your merchant identifier registered with Apple Pay.<br><br>Use the value of the `configuration.merchantId` field from the [`/paymentMethods`](https://docs.adyen.com/api-explorer/#/CheckoutService/latest/post/paymentMethods) response. | String getMerchantIdentifier() | setMerchantIdentifier(String merchantIdentifier) |

## Example (as JSON)

```json
{
  "displayName": "displayName4",
  "domainName": "domainName2",
  "merchantIdentifier": "merchantIdentifier2"
}
```

