
# Google Pay Info 1

Details to provide if `type` is **googlepay**.

## Structure

`GooglePayInfo1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Google Pay [Merchant ID](https://support.google.com/paymentscenter/answer/7163092?hl=en). Character length and limitations: 16 alphanumeric characters or 20 numeric characters.<br><br>**Constraints**: *Minimum Length*: `16`, *Maximum Length*: `20` | String getMerchantId() | setMerchantId(String merchantId) |
| `ReuseMerchantId` | `Boolean` | Optional | Indicates whether the Google Pay Merchant ID is used for several merchant accounts. Default value: **false**. | Boolean getReuseMerchantId() | setReuseMerchantId(Boolean reuseMerchantId) |

## Example (as JSON)

```json
{
  "merchantId": "merchantId2",
  "reuseMerchantId": false
}
```

