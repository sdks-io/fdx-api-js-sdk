
# Certification Metric Entity

A single certification performance metric

*This model accepts additional fields of type unknown.*

## Structure

`CertificationMetricEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reportStartTimestamp` | `string \| undefined` | Optional | When the reported metrics period began |
| `reportEndTimestamp` | `string \| undefined` | Optional | When the reported metrics period ended |
| `metricsName` | `string \| undefined` | Optional | Any provider descriptive name for the measurement. Optional, can be omitted if operationIds are returned |
| `operationIds` | [`FdxResourceOperationId[] \| undefined`](../../doc/models/fdx-resource-operation-id.md) | Optional | One or more Operation IDs for which these metrics apply. Optional, can be omitted if metricsName is returned |
| `responseTimeAverage` | `number \| undefined` | Optional | The self-reported average response time in milliseconds for all combined data responses |
| `averageUpTime` | `number \| undefined` | Optional | See the Certification Performance section that describes how this measurement will be calculated, defines the % of availability during the measurement |
| `reportTimestamp` | `string \| undefined` | Optional | Time when these performance and availability metrics were created |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "reportStartTimestamp": "07/15/2021 14:46:41",
  "reportEndTimestamp": "07/15/2021 14:46:41",
  "reportTimestamp": "07/15/2021 14:46:41",
  "metricsName": "metricsName2",
  "operationIds": [
    "getPaymentsForRecurringPayment",
    "getRecurringPayment"
  ],
  "responseTimeAverage": 130.24,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

