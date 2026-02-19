
# Checkout Bank Transfer Action

## Structure

`CheckoutBankTransferAction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountNumber` | `String` | Optional | The account number of the bank transfer. | String getAccountNumber() | setAccountNumber(String accountNumber) |
| `BankCode` | `String` | Optional | The bank code of the bank transfer. | String getBankCode() | setBankCode(String bankCode) |
| `Beneficiary` | `String` | Optional | The name of the account holder. | String getBeneficiary() | setBeneficiary(String beneficiary) |
| `Bic` | `String` | Optional | The BIC of the IBAN. | String getBic() | setBic(String bic) |
| `BranchCode` | `String` | Optional | The branch code of the bank transfer. | String getBranchCode() | setBranchCode(String branchCode) |
| `DownloadUrl` | `String` | Optional | The url to download payment details with. | String getDownloadUrl() | setDownloadUrl(String downloadUrl) |
| `Iban` | `String` | Optional | The IBAN of the bank transfer. | String getIban() | setIban(String iban) |
| `PaymentMethodType` | `String` | Optional | Specifies the payment method. | String getPaymentMethodType() | setPaymentMethodType(String paymentMethodType) |
| `Reference` | `String` | Optional | The transfer reference. | String getReference() | setReference(String reference) |
| `RoutingNumber` | `String` | Optional | The routing number of the bank transfer. | String getRoutingNumber() | setRoutingNumber(String routingNumber) |
| `ShopperEmail` | `String` | Optional | The e-mail of the shopper, included if an e-mail was sent to the shopper. | String getShopperEmail() | setShopperEmail(String shopperEmail) |
| `SortCode` | `String` | Optional | The sort code of the bank transfer. | String getSortCode() | setSortCode(String sortCode) |
| `TotalAmount` | [`Amount10`](../../doc/models/amount-10.md) | Optional | The amount of the bank transfer. | Amount10 getTotalAmount() | setTotalAmount(Amount10 totalAmount) |
| `Type` | `String` | Required, Constant | The type of the action.<br><br>**Value**: `"bankTransfer"` | String getType() | setType(String type) |
| `Url` | `String` | Optional | Specifies the URL to redirect to. | String getUrl() | setUrl(String url) |

## Example (as JSON)

```json
{
  "type": "bankTransfer",
  "accountNumber": "accountNumber4",
  "bankCode": "bankCode8",
  "beneficiary": "beneficiary6",
  "bic": "bic0",
  "branchCode": "branchCode0"
}
```

