
# Receipt Printing 1

Transaction outcomes that you want the terminal to print a merchant receipt or a shopper receipt for.

## Structure

`ReceiptPrinting1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantApproved` | `Boolean` | Optional | Print a merchant receipt when the payment is approved. | Boolean getMerchantApproved() | setMerchantApproved(Boolean merchantApproved) |
| `MerchantCancelled` | `Boolean` | Optional | Print a merchant receipt when the transaction is cancelled. | Boolean getMerchantCancelled() | setMerchantCancelled(Boolean merchantCancelled) |
| `MerchantCaptureApproved` | `Boolean` | Optional | Print a merchant receipt when capturing the payment is approved. | Boolean getMerchantCaptureApproved() | setMerchantCaptureApproved(Boolean merchantCaptureApproved) |
| `MerchantCaptureRefused` | `Boolean` | Optional | Print a merchant receipt when capturing the payment is refused. | Boolean getMerchantCaptureRefused() | setMerchantCaptureRefused(Boolean merchantCaptureRefused) |
| `MerchantRefundApproved` | `Boolean` | Optional | Print a merchant receipt when the refund is approved. | Boolean getMerchantRefundApproved() | setMerchantRefundApproved(Boolean merchantRefundApproved) |
| `MerchantRefundRefused` | `Boolean` | Optional | Print a merchant receipt when the refund is refused. | Boolean getMerchantRefundRefused() | setMerchantRefundRefused(Boolean merchantRefundRefused) |
| `MerchantRefused` | `Boolean` | Optional | Print a merchant receipt when the payment is refused. | Boolean getMerchantRefused() | setMerchantRefused(Boolean merchantRefused) |
| `MerchantVoid` | `Boolean` | Optional | Print a merchant receipt when a previous transaction is voided. | Boolean getMerchantVoid() | setMerchantVoid(Boolean merchantVoid) |
| `ShopperApproved` | `Boolean` | Optional | Print a shopper receipt when the payment is approved. | Boolean getShopperApproved() | setShopperApproved(Boolean shopperApproved) |
| `ShopperCancelled` | `Boolean` | Optional | Print a shopper receipt when the transaction is cancelled. | Boolean getShopperCancelled() | setShopperCancelled(Boolean shopperCancelled) |
| `ShopperCaptureApproved` | `Boolean` | Optional | Print a shopper receipt when capturing the payment is approved. | Boolean getShopperCaptureApproved() | setShopperCaptureApproved(Boolean shopperCaptureApproved) |
| `ShopperCaptureRefused` | `Boolean` | Optional | Print a shopper receipt when capturing the payment is refused. | Boolean getShopperCaptureRefused() | setShopperCaptureRefused(Boolean shopperCaptureRefused) |
| `ShopperRefundApproved` | `Boolean` | Optional | Print a shopper receipt when the refund is approved. | Boolean getShopperRefundApproved() | setShopperRefundApproved(Boolean shopperRefundApproved) |
| `ShopperRefundRefused` | `Boolean` | Optional | Print a shopper receipt when the refund is refused. | Boolean getShopperRefundRefused() | setShopperRefundRefused(Boolean shopperRefundRefused) |
| `ShopperRefused` | `Boolean` | Optional | Print a shopper receipt when the payment is refused. | Boolean getShopperRefused() | setShopperRefused(Boolean shopperRefused) |
| `ShopperVoid` | `Boolean` | Optional | Print a shopper receipt when a previous transaction is voided. | Boolean getShopperVoid() | setShopperVoid(Boolean shopperVoid) |

## Example (as JSON)

```json
{
  "merchantApproved": false,
  "merchantCancelled": false,
  "merchantCaptureApproved": false,
  "merchantCaptureRefused": false,
  "merchantRefundApproved": false
}
```

