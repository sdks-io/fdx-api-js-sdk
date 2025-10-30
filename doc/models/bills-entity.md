
# Bills Entity

The payments due on an account

*This model accepts additional fields of type unknown.*

## Structure

`BillsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `totalPaymentDue` | `number \| undefined` | Optional | Total payment due or next payment due.  Monthly payment due for loans |
| `minimumPaymentDue` | `number \| undefined` | Optional | The minimum amount which is due |
| `dueDate` | `string \| undefined` | Optional | The date that the payment is due |
| `autoPayEnabled` | `boolean \| undefined` | Optional | Whether the user's bill is paid automatically |
| `autoPayAmount` | `number \| undefined` | Optional | The amount of money the user has set to autopay this bill |
| `autoPayDate` | `string \| undefined` | Optional | The date the autopayment is set to trigger for this bill |
| `pastDueAmount` | `number \| undefined` | Optional | The amount that the user should have already paid. The value is negative if user owes money |
| `lastPaymentAmount` | `number \| undefined` | Optional | The amount of the most recent payment |
| `lastPaymentDate` | `string \| undefined` | Optional | The date of most recent payment |
| `statementBalance` | `number \| undefined` | Optional | The amount of the last statement.  The value is negative if the user owes money |
| `statementDate` | `string \| undefined` | Optional | The date the statement was issued |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "dueDate": "2021-07-15",
  "autoPayDate": "2021-07-15",
  "lastPaymentDate": "2021-07-15",
  "statementDate": "2021-07-15",
  "totalPaymentDue": 96.96,
  "minimumPaymentDue": 121.4,
  "autoPayEnabled": false,
  "autoPayAmount": 131.44,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

