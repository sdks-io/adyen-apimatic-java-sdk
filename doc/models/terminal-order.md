
# Terminal Order

## Structure

`TerminalOrder`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BillingEntity` | [`BillingEntity1`](../../doc/models/billing-entity-1.md) | Optional | The details of the entity that the order is billed to. | BillingEntity1 getBillingEntity() | setBillingEntity(BillingEntity1 billingEntity) |
| `CustomerOrderReference` | `String` | Optional | The merchant-defined purchase order number. This will be printed on the packing list. | String getCustomerOrderReference() | setCustomerOrderReference(String customerOrderReference) |
| `Id` | `String` | Optional | The unique identifier of the order. | String getId() | setId(String id) |
| `Items` | [`List<OrderItem>`](../../doc/models/order-item.md) | Optional | The products included in the order. | List<OrderItem> getItems() | setItems(List<OrderItem> items) |
| `OrderDate` | `String` | Optional | The date and time that the order was placed, in UTC ISO 8601 format. For example, "2011-12-03T10:15:30Z". | String getOrderDate() | setOrderDate(String orderDate) |
| `ShippingLocation` | [`ShippingLocation1`](../../doc/models/shipping-location-1.md) | Optional | The details of the location where the order is shipped to. | ShippingLocation1 getShippingLocation() | setShippingLocation(ShippingLocation1 shippingLocation) |
| `Status` | `String` | Optional | The processing status of the order. | String getStatus() | setStatus(String status) |
| `TrackingUrl` | `String` | Optional | The URL, provided by the carrier company, where the shipment can be tracked. | String getTrackingUrl() | setTrackingUrl(String trackingUrl) |

## Example (as JSON)

```json
{
  "billingEntity": {
    "address": {
      "city": "city6",
      "companyName": "companyName8",
      "country": "country0",
      "postalCode": "postalCode8",
      "stateOrProvince": "stateOrProvince4"
    },
    "email": "email0",
    "id": "id6",
    "name": "name6",
    "taxId": "taxId2"
  },
  "customerOrderReference": "customerOrderReference0",
  "id": "id8",
  "items": [
    {
      "id": "id8",
      "installments": 204,
      "name": "name8",
      "quantity": 22
    },
    {
      "id": "id8",
      "installments": 204,
      "name": "name8",
      "quantity": 22
    }
  ],
  "orderDate": "orderDate2"
}
```

