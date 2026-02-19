
# Additional Data Open Invoice

## Structure

`AdditionalDataOpenInvoice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OpeninvoicedataMerchantData` | `String` | Optional | Holds different merchant data points like product, purchase, customer, and so on. It takes data in a Base64 encoded string.<br><br>The `merchantData` parameter needs to be added to the `openinvoicedata` signature at the end.<br><br>Since the field is optional, if it's not included it does not impact computing the merchant signature.<br><br>Applies only to Klarna.<br><br>You can contact Klarna for the format and structure of the string. | String getOpeninvoicedataMerchantData() | setOpeninvoicedataMerchantData(String openinvoicedataMerchantData) |
| `OpeninvoicedataNumberOfLines` | `String` | Optional | The number of invoice lines included in `openinvoicedata`.<br><br>There needs to be at least one line, so `numberOfLines` needs to be at least 1. | String getOpeninvoicedataNumberOfLines() | setOpeninvoicedataNumberOfLines(String openinvoicedataNumberOfLines) |
| `OpeninvoicedataRecipientFirstName` | `String` | Optional | First name of the recipient. If the delivery address and the billing address are different, specify the `recipientFirstName` and `recipientLastName` to share the delivery address with Klarna. Otherwise, only the billing address is shared with Klarna. | String getOpeninvoicedataRecipientFirstName() | setOpeninvoicedataRecipientFirstName(String openinvoicedataRecipientFirstName) |
| `OpeninvoicedataRecipientLastName` | `String` | Optional | Last name of the recipient. If the delivery address and the billing address are different, specify the `recipientFirstName` and `recipientLastName` to share the delivery address with Klarna. Otherwise, only the billing address is shared with Klarna. | String getOpeninvoicedataRecipientLastName() | setOpeninvoicedataRecipientLastName(String openinvoicedataRecipientLastName) |
| `OpeninvoicedataLineItemNrCurrencyCode` | `String` | Optional | The three-character ISO currency code. | String getOpeninvoicedataLineItemNrCurrencyCode() | setOpeninvoicedataLineItemNrCurrencyCode(String openinvoicedataLineItemNrCurrencyCode) |
| `OpeninvoicedataLineItemNrDescription` | `String` | Optional | A text description of the product the invoice line refers to. | String getOpeninvoicedataLineItemNrDescription() | setOpeninvoicedataLineItemNrDescription(String openinvoicedataLineItemNrDescription) |
| `OpeninvoicedataLineItemNrItemAmount` | `String` | Optional | The price for one item in the invoice line, represented in minor units.<br><br>The due amount for the item, VAT excluded. | String getOpeninvoicedataLineItemNrItemAmount() | setOpeninvoicedataLineItemNrItemAmount(String openinvoicedataLineItemNrItemAmount) |
| `OpeninvoicedataLineItemNrItemId` | `String` | Optional | A unique id for this item. Required for RatePay if the description of each item is not unique. | String getOpeninvoicedataLineItemNrItemId() | setOpeninvoicedataLineItemNrItemId(String openinvoicedataLineItemNrItemId) |
| `OpeninvoicedataLineItemNrItemVatAmount` | `String` | Optional | The VAT due for one item in the invoice line, represented in minor units. | String getOpeninvoicedataLineItemNrItemVatAmount() | setOpeninvoicedataLineItemNrItemVatAmount(String openinvoicedataLineItemNrItemVatAmount) |
| `OpeninvoicedataLineItemNrItemVatPercentage` | `String` | Optional | The VAT percentage for one item in the invoice line, represented in minor units.<br><br>For example, 19% VAT is specified as 1900. | String getOpeninvoicedataLineItemNrItemVatPercentage() | setOpeninvoicedataLineItemNrItemVatPercentage(String openinvoicedataLineItemNrItemVatPercentage) |
| `OpeninvoicedataLineItemNrNumberOfItems` | `String` | Optional | The number of units purchased of a specific product. | String getOpeninvoicedataLineItemNrNumberOfItems() | setOpeninvoicedataLineItemNrNumberOfItems(String openinvoicedataLineItemNrNumberOfItems) |
| `OpeninvoicedataLineItemNrReturnShippingCompany` | `String` | Optional | Name of the shipping company handling the the return shipment. | String getOpeninvoicedataLineItemNrReturnShippingCompany() | setOpeninvoicedataLineItemNrReturnShippingCompany(String openinvoicedataLineItemNrReturnShippingCompany) |
| `OpeninvoicedataLineItemNrReturnTrackingNumber` | `String` | Optional | The tracking number for the return of the shipment. | String getOpeninvoicedataLineItemNrReturnTrackingNumber() | setOpeninvoicedataLineItemNrReturnTrackingNumber(String openinvoicedataLineItemNrReturnTrackingNumber) |
| `OpeninvoicedataLineItemNrReturnTrackingUri` | `String` | Optional | URI where the customer can track the return of their shipment. | String getOpeninvoicedataLineItemNrReturnTrackingUri() | setOpeninvoicedataLineItemNrReturnTrackingUri(String openinvoicedataLineItemNrReturnTrackingUri) |
| `OpeninvoicedataLineItemNrShippingCompany` | `String` | Optional | Name of the shipping company handling the delivery. | String getOpeninvoicedataLineItemNrShippingCompany() | setOpeninvoicedataLineItemNrShippingCompany(String openinvoicedataLineItemNrShippingCompany) |
| `OpeninvoicedataLineItemNrShippingMethod` | `String` | Optional | Shipping method. | String getOpeninvoicedataLineItemNrShippingMethod() | setOpeninvoicedataLineItemNrShippingMethod(String openinvoicedataLineItemNrShippingMethod) |
| `OpeninvoicedataLineItemNrTrackingNumber` | `String` | Optional | The tracking number for the shipment. | String getOpeninvoicedataLineItemNrTrackingNumber() | setOpeninvoicedataLineItemNrTrackingNumber(String openinvoicedataLineItemNrTrackingNumber) |
| `OpeninvoicedataLineItemNrTrackingUri` | `String` | Optional | URI where the customer can track their shipment. | String getOpeninvoicedataLineItemNrTrackingUri() | setOpeninvoicedataLineItemNrTrackingUri(String openinvoicedataLineItemNrTrackingUri) |

## Example (as JSON)

```json
{
  "openinvoicedata.merchantData": "openinvoicedata.merchantData6",
  "openinvoicedata.numberOfLines": "openinvoicedata.numberOfLines8",
  "openinvoicedata.recipientFirstName": "openinvoicedata.recipientFirstName6",
  "openinvoicedata.recipientLastName": "openinvoicedata.recipientLastName6",
  "openinvoicedataLine[itemNr].currencyCode": "openinvoicedataLine[itemNr].currencyCode6"
}
```

