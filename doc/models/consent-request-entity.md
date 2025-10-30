
# Consent Request Entity

Details of request to create new consent grant. This schema is to be used in POST request to Data Provider's `POST /par` endpoint using the Pushed Authorization Request (PAR) method

*This model accepts additional fields of type unknown.*

## Structure

`ConsentRequestEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `durationType` | [`ConsentDurationType \| undefined`](../../doc/models/consent-duration-type.md) | Optional | The type of duration of the consent |
| `durationPeriod` | `number \| undefined` | Optional | The consent duration in days from day of original grant |
| `lookbackPeriod` | `number \| undefined` | Optional | Period, in days, for which historical data may be requested; measured from request time, not grant time |
| `resources` | [`ConsentRequestedResourceEntity[] \| undefined`](../../doc/models/consent-requested-resource-entity.md) | Optional | The requested resource entities |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "durationType": "TIME_BOUND",
  "durationPeriod": 192,
  "lookbackPeriod": 194,
  "resources": [
    {
      "resourceType": "DOCUMENT",
      "dataClusters": [
        "CUSTOMER_PERSONAL"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "resourceType": "DOCUMENT",
      "dataClusters": [
        "CUSTOMER_PERSONAL"
      ],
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

