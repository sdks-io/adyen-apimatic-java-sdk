
# Pay by Bank Plaid Info 1

Details to provide if `type` is **paybybank_plaid**.

## Structure

`PayByBankPlaidInfo1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Logo` | `String` | Optional | Merchant logo (max. size 150kB). Format: Base64-encoded string. | String getLogo() | setLogo(String logo) |
| `TransactionDescription` | [`TransactionDescriptionInfo1`](../../doc/models/transaction-description-info-1.md) | Optional | Information regarding the transaction description.<br><br>> You cannot configure the transaction description in the test environment. | TransactionDescriptionInfo1 getTransactionDescription() | setTransactionDescription(TransactionDescriptionInfo1 transactionDescription) |

## Example (as JSON)

```json
{
  "logo": "logo0",
  "transactionDescription": {
    "doingBusinessAsName": "doingBusinessAsName0",
    "type": "fixed"
  }
}
```

