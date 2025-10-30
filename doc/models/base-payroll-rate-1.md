
# Base Payroll Rate 1

The employee's base payroll rate

*This model accepts additional fields of type unknown.*

## Structure

`BasePayrollRate1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `rate` | [`MonetaryAmount`](../../doc/models/monetary-amount.md) | Required | The amount and currency of the base pay rate of employee |
| `rateType` | [`PayrollRateType2`](../../doc/models/payroll-rate-type-2.md) | Required | Whether the worker's rate is ANNUAL, DAILY, HOURLY, OTHER |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "rate": {
    "amount": 238.12,
    "currency": "JPY",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "rateType": "HOURLY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

