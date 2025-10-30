
# Timeframe Based Limits for a Payment Network

This provides the time-based limits applied to the account within the payment network

*This model accepts additional fields of type unknown.*

## Structure

`TimeframeBasedLimitsForAPaymentNetwork`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `resetsOn` | `string \| undefined` | Optional | Date/time at which this timeframe will reset next |
| `transferMaxAmount` | `number \| undefined` | Optional | Maximum limit of funds that can be transferred to/from the account in this timeframe |
| `transferRemainingAmount` | `number \| undefined` | Optional | Remaining value of the maximum limit of funds that can be transferred to/from the account in this timeframe |
| `maxOccurrence` | `number \| undefined` | Optional | Maximum number of transfers that can be made in this direction for this timeframe |
| `remainingOccurrence` | `number \| undefined` | Optional | Remaining number of transfers that can be made in this direction for this timeframe |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "resetsOn": "2016-03-13T12:52:32.123Z",
  "transferMaxAmount": 33.26,
  "transferRemainingAmount": 124.72,
  "maxOccurrence": 168,
  "remainingOccurrence": 222,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

