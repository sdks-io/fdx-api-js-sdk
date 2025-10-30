
# Availability Entity

Response object for /availability API

*This model accepts additional fields of type unknown.*

## Structure

`AvailabilityEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | [`AvailabilityStatus3 \| undefined`](../../doc/models/availability-status-3.md) | Optional | Status of API availability |
| `description` | `string \| undefined` | Optional | Description of availability status |
| `operationId` | [`FdxResourceOperationId3 \| undefined`](../../doc/models/fdx-resource-operation-id-3.md) | Optional | Operation ID (e.g. name) for this Availability |
| `plannedAvailability` | [`PlannedAvailabilityEntity[] \| undefined`](../../doc/models/planned-availability-entity.md) | Optional | Provider's plan for API availability |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "status": "ALIVE",
  "description": "description4",
  "operationId": "getCertificationMetrics",
  "plannedAvailability": [
    {
      "status": "MAINTENANCE",
      "description": "description6",
      "startTime": "2016-03-13T12:52:32.123Z",
      "endTime": "2016-03-13T12:52:32.123Z",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "status": "MAINTENANCE",
      "description": "description6",
      "startTime": "2016-03-13T12:52:32.123Z",
      "endTime": "2016-03-13T12:52:32.123Z",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "status": "MAINTENANCE",
      "description": "description6",
      "startTime": "2016-03-13T12:52:32.123Z",
      "endTime": "2016-03-13T12:52:32.123Z",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

