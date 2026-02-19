
# Line Item

## Structure

`LineItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AmountExcludingTax` | `Long` | Optional | Item amount excluding the tax, in [minor units](https://docs.adyen.com/development-resources/currency-codes/#minor-units). | Long getAmountExcludingTax() | setAmountExcludingTax(Long amountExcludingTax) |
| `AmountIncludingTax` | `Long` | Optional | Item amount including the tax, in [minor units](https://docs.adyen.com/development-resources/currency-codes/#minor-units). | Long getAmountIncludingTax() | setAmountIncludingTax(Long amountIncludingTax) |
| `Brand` | `String` | Optional | Brand of the item. | String getBrand() | setBrand(String brand) |
| `Color` | `String` | Optional | Color of the item. | String getColor() | setColor(String color) |
| `Description` | `String` | Optional | Description of the line item.<br><br>**Constraints**: *Maximum Length*: `10000` | String getDescription() | setDescription(String description) |
| `Id` | `String` | Optional | ID of the line item. | String getId() | setId(String id) |
| `ImageUrl` | `String` | Optional | Link to the picture of the purchased item. | String getImageUrl() | setImageUrl(String imageUrl) |
| `ItemCategory` | `String` | Optional | Item category, used by the payment methods PayPal and Ratepay. | String getItemCategory() | setItemCategory(String itemCategory) |
| `Manufacturer` | `String` | Optional | Manufacturer of the item. | String getManufacturer() | setManufacturer(String manufacturer) |
| `MarketplaceSellerId` | `String` | Optional | Marketplace seller id. | String getMarketplaceSellerId() | setMarketplaceSellerId(String marketplaceSellerId) |
| `ProductUrl` | `String` | Optional | Link to the purchased item. | String getProductUrl() | setProductUrl(String productUrl) |
| `Quantity` | `Long` | Optional | Number of items. | Long getQuantity() | setQuantity(Long quantity) |
| `ReceiverEmail` | `String` | Optional | Email associated with the given product in the basket (usually in electronic gift cards). | String getReceiverEmail() | setReceiverEmail(String receiverEmail) |
| `Size` | `String` | Optional | Size of the item. | String getSize() | setSize(String size) |
| `Sku` | `String` | Optional | Stock keeping unit. | String getSku() | setSku(String sku) |
| `TaxAmount` | `Long` | Optional | Tax amount, in [minor units](https://docs.adyen.com/development-resources/currency-codes/#minor-units). | Long getTaxAmount() | setTaxAmount(Long taxAmount) |
| `TaxPercentage` | `Long` | Optional | Tax percentage, represented as a [basis point](https://en.wikipedia.org/wiki/Basis_point) integer. For example:<br><br>- **530** for 5.3% (five point three percent)<br>- **2100** for 21% (twenty-one percent) | Long getTaxPercentage() | setTaxPercentage(Long taxPercentage) |
| `Upc` | `String` | Optional | Universal Product Code. | String getUpc() | setUpc(String upc) |

## Example (as JSON)

```json
{
  "amountExcludingTax": 36,
  "amountIncludingTax": 146,
  "brand": "brand0",
  "color": "color0",
  "description": "description6"
}
```

