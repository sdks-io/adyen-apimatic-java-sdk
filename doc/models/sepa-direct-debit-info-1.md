
# Sepa Direct Debit Info 1

Details to provide if `type` is **sepadirectdebit**.

## Structure

`SepaDirectDebitInfo1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CreditorId` | `String` | Optional | Creditor id | String getCreditorId() | setCreditorId(String creditorId) |
| `TransactionDescription` | [`TransactionDescriptionInfo1`](../../doc/models/transaction-description-info-1.md) | Optional | Information regarding the transaction description.<br><br>> You cannot configure the transaction description in the test environment. | TransactionDescriptionInfo1 getTransactionDescription() | setTransactionDescription(TransactionDescriptionInfo1 transactionDescription) |

## Example (as JSON)

```json
{
  "creditorId": "creditorId4",
  "transactionDescription": {
    "doingBusinessAsName": "doingBusinessAsName0",
    "type": "fixed"
  }
}
```

