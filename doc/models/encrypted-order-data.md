
# Encrypted Order Data

## Structure

`EncryptedOrderData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OrderData` | `String` | Required | The encrypted order data.<br><br>**Constraints**: *Maximum Length*: `5000` | String getOrderData() | setOrderData(String orderData) |
| `PspReference` | `String` | Required | The `pspReference` that belongs to the order. | String getPspReference() | setPspReference(String pspReference) |

## Example (as JSON)

```json
{
  "orderData": "orderData0",
  "pspReference": "pspReference0"
}
```

