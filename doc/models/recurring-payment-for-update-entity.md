
# Recurring Payment for Update Entity

Used to create or update a recurring payment. Financial institution is free to adjust the payment date to accommodate weekends and holidays

*This model accepts additional fields of type unknown.*

## Structure

`RecurringPaymentForUpdateEntity`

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
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "frequency": "WEEKLY",
  "fromAccountId": "fromAccountId4",
  "toPayeeId": "toPayeeId8",
  "amount": 136.12,
  "dueDate": "2021-07-15",
  "duration": {
    "type": "NOEND",
    "numberOfTimes": 181.2,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "merchantAccountId": "merchantAccountId8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

