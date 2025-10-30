
# Transfer Entity

A single transfer of money. Refer to Transfers for a list of multiple transfers.

*This model accepts additional fields of type unknown.*

## Structure

`TransferEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transferId` | `string \| undefined` | Optional | Client generated, long-term persistent identity of the transfer action. This ID should be maintained and returned by institution<br><br>**Constraints**: *Maximum Length*: `256` |
| `fromAccountId` | `string \| undefined` | Optional | Long-term persistent identity of the source account<br><br>**Constraints**: *Maximum Length*: `256` |
| `toAccountId` | `string \| undefined` | Optional | Long-term persistent identity of the destination account<br><br>**Constraints**: *Maximum Length*: `256` |
| `amount` | `number \| undefined` | Optional | Positive amount of money to be transferred |
| `memo` | `string \| undefined` | Optional | User-entered reason for transfer<br><br>**Constraints**: *Maximum Length*: `255` |
| `paymentDetails` | [`PaymentDetailsEntity \| undefined`](../../doc/models/payment-details-entity.md) | Optional | Payment details |
| `referenceId` | `string \| undefined` | Optional | Long-term persistent identifier for transfer attempt<br><br>**Constraints**: *Maximum Length*: `256` |
| `status` | [`PaymentStatus1 \| undefined`](../../doc/models/payment-status-1.md) | Optional | CANCELLED, FAILED, NOFUNDS, PROCESSED, PROCESSING, SCHEDULED |
| `transferTime` | `string \| undefined` | Optional | Date of transfer attempt |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "transferTime": "07/15/2021 14:46:41",
  "transferId": "transferId6",
  "fromAccountId": "fromAccountId2",
  "toAccountId": "toAccountId2",
  "amount": 204.6,
  "memo": "memo2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

