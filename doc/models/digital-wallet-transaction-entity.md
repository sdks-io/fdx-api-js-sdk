
# Digital Wallet Transaction Entity

A transaction on a digital wallet account

*This model accepts additional fields of type unknown.*

## Structure

`DigitalWalletTransactionEntity`

## Inherits From

[`Transaction`](../../doc/models/transaction.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactionType` | [`DigitalWalletTransactionType2 \| undefined`](../../doc/models/digital-wallet-transaction-type-2.md) | Optional | ADJUSTMENT, BILL_PAYMENT, CREDIT, DEBIT, DEPOSIT, DIRECT_DEPOSIT, DIVIDEND, FEE, INTEREST, MERCHANT_PAYMENT, MERCHANT_REFUND, TRANSFER_IN, TRANSFER_OUT, WITHDRAWAL |
| `payee` | `string \| undefined` | Optional | Payee name<br><br>**Constraints**: *Maximum Length*: `255` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "accountCategory": "Digital Wallet Transaction entity",
  "accountId": "accountId4",
  "transactionId": "transactionId4",
  "referenceTransactionId": "referenceTransactionId4",
  "postedTimestamp": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "transactionType": "DIVIDEND",
  "payee": "payee4"
}
```

