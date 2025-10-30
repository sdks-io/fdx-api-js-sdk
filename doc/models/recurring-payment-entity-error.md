
# Recurring Payment Entity Error

A recurring payment. Financial institution is free to adjust the payment date to accommodate weekends and holidays

*This model accepts additional fields of type unknown.*

## Structure

`RecurringPaymentEntityError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `frequency` | [`RecurringPaymentFrequency2`](../../doc/models/recurring-payment-frequency-2.md) | Required | Defines how often the payment repeats |
| `duration` | [`RecurringPaymentDurationEntity2 \| undefined`](../../doc/models/recurring-payment-duration-entity-2.md) | Optional | Defines how long the payment repeats for |
| `fromAccountId` | `string` | Required | ID of the account used to source funds for payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `toPayeeId` | `string` | Required | ID of the payee to receive funds for the payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `amount` | `number` | Required | Amount for the payment. Must be positive<br><br>**Constraints**: `>= 0` |
| `merchantAccountId` | `string \| undefined` | Optional | User's account identifier with the merchant |
| `dueDate` | `string` | Required | Date that the funds are scheduled to be delivered |
| `recurringPaymentId` | `string \| undefined` | Optional | Uniquely identifies a recurring payment. Used within the API to reference a recurring payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `scheduledTimestamp` | `string \| undefined` | Optional | When the recurring payment was scheduled |
| `cancelledTimestamp` | `string \| undefined` | Optional | When the recurring payment was cancelled |
| `processedTimestamp` | `string \| undefined` | Optional | When the last payment executed |
| `failedTimestamp` | `string \| undefined` | Optional | When the recurring payment failed |
| `status` | [`RecurringPaymentStatus2`](../../doc/models/recurring-payment-status-2.md) | Required | Defines the status of the recurring payment |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "frequency": "BIWEEKLY",
  "fromAccountId": "fromAccountId8",
  "toPayeeId": "toPayeeId2",
  "amount": 55.96,
  "dueDate": "2021-07-15",
  "scheduledTimestamp": "07/15/2021 14:46:41",
  "cancelledTimestamp": "07/15/2021 14:46:41",
  "processedTimestamp": "07/15/2021 14:46:41",
  "failedTimestamp": "07/15/2021 14:46:41",
  "status": "PROCESSED",
  "duration": {
    "type": "NOEND",
    "numberOfTimes": 181.2,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "merchantAccountId": "merchantAccountId2",
  "recurringPaymentId": "recurringPaymentId6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

