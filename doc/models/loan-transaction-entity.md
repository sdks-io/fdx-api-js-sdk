
# Loan Transaction Entity

A transaction on a loan account

*This model accepts additional fields of type unknown.*

## Structure

`LoanTransactionEntity`

## Inherits From

[`Transaction`](../../doc/models/transaction.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactionType` | [`LoanTransactionType2 \| undefined`](../../doc/models/loan-transaction-type-2.md) | Optional | PAYMENT, FEE, ADJUSTMENT, INTEREST |
| `paymentDetails` | [`PaymentDetailsEntity \| undefined`](../../doc/models/payment-details-entity.md) | Optional | Breakdown of payment details |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "accountCategory": "Loan Transaction entity",
  "accountId": "accountId4",
  "transactionId": "transactionId4",
  "referenceTransactionId": "referenceTransactionId4",
  "postedTimestamp": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "transactionType": "LUMP_SUM_PAYMENT",
  "paymentDetails": {
    "principalAmount": 147.58,
    "interestAmount": 32.1,
    "insuranceAmount": 96.02,
    "escrowAmount": 117.32,
    "pmiAmount": 250.6,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  }
}
```

