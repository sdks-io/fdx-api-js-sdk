
# Notification Payload Entity

Custom key-value pairs payload for a notification

*This model accepts additional fields of type unknown.*

## Structure

`NotificationPayloadEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | ID for the origination entity related to the notification |
| `idType` | [`NotificationPayloadIdType2 \| undefined`](../../doc/models/notification-payload-id-type-2.md) | Optional | Type of entity causing origination of the notification with the given ID |
| `customFields` | [`FiAttributeEntity \| undefined`](../../doc/models/fi-attribute-entity.md) | Optional | Custom key-value pairs for a notification |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id4",
  "idType": "MAINTENANCE",
  "customFields": {
    "name": "name0",
    "value": "value2",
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

