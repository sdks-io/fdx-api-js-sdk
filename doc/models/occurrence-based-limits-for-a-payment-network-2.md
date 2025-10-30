
# Occurrence Based Limits for a Payment Network 2

The transfer limits taking effect from all the timeframe limits

*This model accepts additional fields of type unknown.*

## Structure

`OccurrenceBasedLimitsForAPaymentNetwork2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transferMaxAmount` | `number \| undefined` | Optional | Maximum limit of funds that can be transferred to/from the account using the timeframe limits |
| `transferRemainingAmount` | `number \| undefined` | Optional | Remaining value of the maximum limit of funds that can be transferred to/from the account using the timeframe limits |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "transferMaxAmount": 109.44,
  "transferRemainingAmount": 200.9,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

