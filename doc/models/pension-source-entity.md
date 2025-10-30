
# Pension Source Entity

The source of pension funds

*This model accepts additional fields of type unknown.*

## Structure

`PensionSourceEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `displayName` | `string \| undefined` | Optional | Name of the source |
| `amount` | `number \| undefined` | Optional | Benefit Amount |
| `paymentOption` | `string \| undefined` | Optional | Form of payment |
| `asOfDate` | `string \| undefined` | Optional | Date benefit was calculated |
| `frequency` | [`PaymentFrequency3 \| undefined`](../../doc/models/payment-frequency-3.md) | Optional | ANNUALLY, BIWEEKLY, DAILY, MONTHLY, SEMIANNUALLY, SEMIMONTHLY, WEEKLY |
| `startDate` | `string \| undefined` | Optional | Assumed retirement date. As of date amount is payable |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "asOfDate": "2021-07-15",
  "startDate": "2021-07-15",
  "displayName": "displayName6",
  "amount": 39.82,
  "paymentOption": "paymentOption2",
  "frequency": "DAILY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

