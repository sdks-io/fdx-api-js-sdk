
# Planned Availability Entity

Provider's plan for API availability

*This model accepts additional fields of type unknown.*

## Structure

`PlannedAvailabilityEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | [`AvailabilityStatus1 \| undefined`](../../doc/models/availability-status-1.md) | Optional | API availability status for this time period |
| `description` | `string \| undefined` | Optional | Description of API availability status |
| `startTime` | `string \| undefined` | Optional | Start time for this status period |
| `endTime` | `string \| undefined` | Optional | End time for this status period |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "startTime": "07/15/2021 14:46:41",
  "endTime": "07/15/2021 14:46:41",
  "status": "ALIVE",
  "description": "description0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

