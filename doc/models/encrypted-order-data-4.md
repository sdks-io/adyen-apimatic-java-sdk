
# Encrypted Order Data 4

The order request object that contains a pspReference that represents the order and the matching encrypted order data.

## Structure

`EncryptedOrderData4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OrderData` | `String` | Required | The encrypted order data.<br><br>**Constraints**: *Maximum Length*: `5000` | String getOrderData() | setOrderData(String orderData) |
| `PspReference` | `String` | Required | The `pspReference` that belongs to the order. | String getPspReference() | setPspReference(String pspReference) |

## Example (as JSON)

```json
{
  "orderData": "orderData6",
  "pspReference": "pspReference6"
}
```

