
# Availability Entity 1

Whether and how this API is currently supported

*This model accepts additional fields of type unknown.*

## Structure

`AvailabilityEntity1`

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
  "status": "MAINTENANCE",
  "description": "description4",
  "operationId": "createPaymentMethod",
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
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

