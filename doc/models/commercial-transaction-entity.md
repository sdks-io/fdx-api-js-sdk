
# Commercial Transaction Entity

A transaction on a commercial account type

*This model accepts additional fields of type unknown.*

## Structure

`CommercialTransactionEntity`

## Inherits From

[`Transaction`](../../doc/models/transaction.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `immediateAvailableBalance` | `number \| undefined` | Optional | Immediate available balance |
| `nextDayAvailableBalance` | `number \| undefined` | Optional | Next day available balance |
| `twoDaysPlusAvailableBalance` | `number \| undefined` | Optional | Two days plus available balance |
| `referenceBankId` | `string \| undefined` | Optional | Reference bank id |
| `referenceBranchId` | `string \| undefined` | Optional | Reference branch id |
| `referenceCustomerId` | `string \| undefined` | Optional | Reference customer id |
| `commercialCode` | [`CommercialCodeEntity1 \| undefined`](../../doc/models/commercial-code-entity-1.md) | Optional | The code for a specific treasury management defined field |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "accountCategory": "Commercial Transaction entity",
  "accountId": "accountId4",
  "transactionId": "transactionId4",
  "referenceTransactionId": "referenceTransactionId4",
  "postedTimestamp": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "immediateAvailableBalance": 89.1,
  "nextDayAvailableBalance": 186.56,
  "twoDaysPlusAvailableBalance": 86.66,
  "referenceBankId": "referenceBankId4",
  "referenceBranchId": "referenceBranchId8"
}
```

