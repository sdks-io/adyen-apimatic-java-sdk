
# Merchant Risk Indicator 1

Additional risk fields for 3D Secure 2.

> For 3D Secure 2 transactions, we recommend that you include this object to increase the chances of achieving a frictionless flow.

## Structure

`MerchantRiskIndicator1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AddressMatch` | `Boolean` | Optional | Whether the chosen delivery address is identical to the billing address. | Boolean getAddressMatch() | setAddressMatch(Boolean addressMatch) |
| `DeliveryAddressIndicator` | [`DeliveryAddressIndicator`](../../doc/models/delivery-address-indicator.md) | Optional | Indicator regarding the delivery address.<br>Allowed values:<br><br>* `shipToBillingAddress`<br>* `shipToVerifiedAddress`<br>* `shipToNewAddress`<br>* `shipToStore`<br>* `digitalGoods`<br>* `goodsNotShipped`<br>* `other` | DeliveryAddressIndicator getDeliveryAddressIndicator() | setDeliveryAddressIndicator(DeliveryAddressIndicator deliveryAddressIndicator) |
| `DeliveryEmail` | `String` | Optional | The delivery email address (for digital goods). | String getDeliveryEmail() | setDeliveryEmail(String deliveryEmail) |
| `DeliveryEmailAddress` | `String` | Optional | For Electronic delivery, the email address to which the merchandise was delivered. Maximum length: 254 characters.<br><br>**Constraints**: *Maximum Length*: `254` | String getDeliveryEmailAddress() | setDeliveryEmailAddress(String deliveryEmailAddress) |
| `DeliveryTimeframe` | [`DeliveryTimeframe`](../../doc/models/delivery-timeframe.md) | Optional | The estimated delivery time for the shopper to receive the goods.<br>Allowed values:<br><br>* `electronicDelivery`<br>* `sameDayShipping`<br>* `overnightShipping`<br>* `twoOrMoreDaysShipping` | DeliveryTimeframe getDeliveryTimeframe() | setDeliveryTimeframe(DeliveryTimeframe deliveryTimeframe) |
| `GiftCardAmount` | [`Amount7`](../../doc/models/amount-7.md) | Optional | For prepaid or gift card purchase, the purchase amount total of prepaid or gift card(s). | Amount7 getGiftCardAmount() | setGiftCardAmount(Amount7 giftCardAmount) |
| `GiftCardCount` | `Integer` | Optional | For prepaid or gift card purchase, total count of individual prepaid or gift cards/codes purchased. | Integer getGiftCardCount() | setGiftCardCount(Integer giftCardCount) |
| `GiftCardCurr` | `String` | Optional | For prepaid or gift card purchase, [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html) three-digit currency code of the gift card, other than those listed in Table A.5 of the EMVCo 3D Secure Protocol and Core Functions Specification. | String getGiftCardCurr() | setGiftCardCurr(String giftCardCurr) |
| `PreOrderDate` | `LocalDateTime` | Optional | For pre-order purchases, the expected date this product will be available to the shopper. | LocalDateTime getPreOrderDate() | setPreOrderDate(LocalDateTime preOrderDate) |
| `PreOrderPurchase` | `Boolean` | Optional | Indicator for whether this transaction is for pre-ordering a product. | Boolean getPreOrderPurchase() | setPreOrderPurchase(Boolean preOrderPurchase) |
| `PreOrderPurchaseInd` | `String` | Optional | Indicates whether Cardholder is placing an order for merchandise with a future availability or release date. | String getPreOrderPurchaseInd() | setPreOrderPurchaseInd(String preOrderPurchaseInd) |
| `ReorderItems` | `Boolean` | Optional | Indicator for whether the shopper has already purchased the same items in the past. | Boolean getReorderItems() | setReorderItems(Boolean reorderItems) |
| `ReorderItemsInd` | `String` | Optional | Indicates whether the cardholder is reordering previously purchased merchandise. | String getReorderItemsInd() | setReorderItemsInd(String reorderItemsInd) |
| `ShipIndicator` | `String` | Optional | Indicates shipping method chosen for the transaction. | String getShipIndicator() | setShipIndicator(String shipIndicator) |

## Example (as JSON)

```json
{
  "addressMatch": false,
  "deliveryAddressIndicator": "shipToBillingAddress",
  "deliveryEmail": "deliveryEmail8",
  "deliveryEmailAddress": "deliveryEmailAddress8",
  "deliveryTimeframe": "overnightShipping"
}
```

