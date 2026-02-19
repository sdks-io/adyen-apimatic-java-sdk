
# Cartes Bancaires Info

## Structure

`CartesBancairesInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Siret` | `String` | Required | Cartes Bancaires SIRET. Format: 14 digits. | String getSiret() | setSiret(String siret) |
| `TransactionDescription` | [`TransactionDescriptionInfo1`](../../doc/models/transaction-description-info-1.md) | Optional | Information regarding the transaction description.<br><br>> You cannot configure the transaction description in the test environment. | TransactionDescriptionInfo1 getTransactionDescription() | setTransactionDescription(TransactionDescriptionInfo1 transactionDescription) |

## Example (as JSON)

```json
{
  "siret": "siret6",
  "transactionDescription": {
    "doingBusinessAsName": "doingBusinessAsName0",
    "type": "fixed"
  }
}
```

