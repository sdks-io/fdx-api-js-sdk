
# Payment Details Entity

Breakdown of payment details

*This model accepts additional fields of type unknown.*

## Structure

`PaymentDetailsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `principalAmount` | `number \| undefined` | Optional | The amount of payment applied to principal |
| `interestAmount` | `number \| undefined` | Optional | The amount of payment applied to interest |
| `insuranceAmount` | `number \| undefined` | Optional | The amount of payment applied to life/health/accident insurance on the loan |
| `escrowAmount` | `number \| undefined` | Optional | The amount of payment applied to escrow |
| `pmiAmount` | `number \| undefined` | Optional | The amount of payment applied to PMI |
| `feesAmount` | `number \| undefined` | Optional | The amount of payment applied to fees |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "principalAmount": 241.1,
  "interestAmount": 61.42,
  "insuranceAmount": 189.54,
  "escrowAmount": 210.84,
  "pmiAmount": 88.12,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

