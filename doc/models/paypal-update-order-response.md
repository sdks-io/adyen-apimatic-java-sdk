
# Paypal Update Order Response

## Structure

`PaypalUpdateOrderResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PaymentData` | `String` | Required | The updated paymentData. | String getPaymentData() | setPaymentData(String paymentData) |
| `Status` | [`Status3`](../../doc/models/status-3.md) | Required | The status of the request. This indicates whether the order was successfully updated with PayPal. | Status3 getStatus() | setStatus(Status3 status) |

## Example (as JSON)

```json
{
  "paymentData": "paymentData0",
  "status": "error"
}
```

