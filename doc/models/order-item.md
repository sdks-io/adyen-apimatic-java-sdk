
# Order Item

## Structure

`OrderItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | The unique identifier of the product. | String getId() | setId(String id) |
| `Installments` | `Long` | Optional | The number of installments for the specified product `id`. | Long getInstallments() | setInstallments(Long installments) |
| `Name` | `String` | Optional | The name of the product. | String getName() | setName(String name) |
| `Quantity` | `Integer` | Optional | The number of items with the specified product `id` included in the order. | Integer getQuantity() | setQuantity(Integer quantity) |

## Example (as JSON)

```json
{
  "id": "id2",
  "installments": 214,
  "name": "name2",
  "quantity": 32
}
```

