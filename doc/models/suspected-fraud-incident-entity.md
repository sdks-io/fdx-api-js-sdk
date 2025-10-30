
# Suspected Fraud Incident Entity

Notification of suspected fraud

*This model accepts additional fields of type unknown.*

## Structure

`SuspectedFraudIncidentEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string \| undefined` | Optional | Extensible string enum identifying the type of suspected fraud. Initially this will always be set to "ACCOUNT_TAKEOVER". Additional values may be defined in the future<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `256` |
| `suspectedIncidentId` | `string \| undefined` | Optional | Unique identifier for the suspected fraud incident<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `256` |
| `reason` | `string \| undefined` | Optional | Free text justification for suspecting fraud<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `256` |
| `fiAttributes` | [`FiAttributeEntity[] \| undefined`](../../doc/models/fi-attribute-entity.md) | Optional | Array of financial institution-specific attributes. Can be used to provide additional structured context on the suspected fraud for the FI to use in determining a resolution |
| `reporter` | [`PartyEntity \| undefined`](../../doc/models/party-entity.md) | Optional | Identity of the party responsible for identifying and reporting the suspected fraud. This might be the DP, DAP, a vendor, a payment network, or other entity |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "type": "ACCOUNT_TAKEOVER",
  "suspectedIncidentId": "0a318518-ca16-4e66-be76-865a632ea771",
  "reason": "User-submitted identity data did not match account",
  "fiAttributes": [
    {
      "name": "name6",
      "value": "value8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "name": "name6",
      "value": "value8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "reporter": {
    "name": "name2",
    "type": "DATA_RECIPIENT",
    "homeUri": "homeUri6",
    "logoUri": "logoUri0",
    "registry": "ICANN",
    "registeredEntityName": "registeredEntityName0",
    "registeredEntityId": "registeredEntityId8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

