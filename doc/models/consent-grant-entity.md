
# Consent Grant Entity

Record of user consent

*This model accepts additional fields of type unknown.*

## Structure

`ConsentGrantEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | The persistent identifier of the consent<br><br>**Constraints**: *Maximum Length*: `256` |
| `status` | [`ConsentGrantStatus3 \| undefined`](../../doc/models/consent-grant-status-3.md) | Optional | The current status of the consent |
| `parties` | [`PartyEntity[] \| undefined`](../../doc/models/party-entity.md) | Optional | The non-end user parties participating in the Consent Grant |
| `createdTime` | `string \| undefined` | Optional | When the consent was initially granted |
| `expirationTime` | `string \| undefined` | Optional | When the consent grant will become expired |
| `updatedTime` | `string \| undefined` | Optional | When the consent grant was updated |
| `durationType` | [`ConsentDurationType \| undefined`](../../doc/models/consent-duration-type.md) | Optional | The type of duration of the consent |
| `durationPeriod` | `number \| undefined` | Optional | The consent duration in days from day of original grant |
| `lookbackPeriod` | `number \| undefined` | Optional | Period, in days, for which historical data may be requested; measured from request time, not grant time |
| `resources` | [`ConsentGrantResourceEntity[] \| undefined`](../../doc/models/consent-grant-resource-entity.md) | Optional | The permissioned resource entities |
| `links` | [`HateoasLink[] \| undefined`](../../doc/models/hateoas-link.md) | Optional | Links for related Consent Grant records |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "createdTime": "07/15/2021 14:46:41",
  "expirationTime": "07/15/2021 14:46:41",
  "updatedTime": "07/15/2021 14:46:41",
  "id": "id6",
  "status": "ACTIVE",
  "parties": [
    {
      "name": "name2",
      "type": "MERCHANT",
      "homeUri": "homeUri4",
      "logoUri": "logoUri0",
      "registry": "FDX",
      "registeredEntityName": "registeredEntityName0",
      "registeredEntityId": "registeredEntityId8",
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

