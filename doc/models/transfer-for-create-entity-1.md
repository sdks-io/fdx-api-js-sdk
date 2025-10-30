
# Transfer for Create Entity 1

Data of the transfer request

*This model accepts additional fields of type unknown.*

## Structure

`TransferForCreateEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transferId` | `string \| undefined` | Optional | Client generated, long-term persistent identity of the transfer action. This ID should be maintained and returned by institution<br><br>**Constraints**: *Maximum Length*: `256` |
| `fromAccountId` | `string \| undefined` | Optional | Long-term persistent identity of the source account<br><br>**Constraints**: *Maximum Length*: `256` |
| `toAccountId` | `string \| undefined` | Optional | Long-term persistent identity of the destination account<br><br>**Constraints**: *Maximum Length*: `256` |
| `amount` | `number \| undefined` | Optional | Positive amount of money to be transferred |
| `memo` | `string \| undefined` | Optional | User-entered reason for transfer<br><br>**Constraints**: *Maximum Length*: `255` |
| `paymentDetails` | [`PaymentDetailsEntity \| undefined`](../../doc/models/payment-details-entity.md) | Optional | Payment details |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "transferId": "transferId8",
  "fromAccountId": "fromAccountId4",
  "toAccountId": "toAccountId0",
  "amount": 112.62,
  "memo": "memo4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

