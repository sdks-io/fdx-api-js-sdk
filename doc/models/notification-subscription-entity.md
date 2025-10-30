
# Notification Subscription Entity

Provides the fields of a notification subscription

*This model accepts additional fields of type unknown.*

## Structure

`NotificationSubscriptionEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`NotificationType`](../../doc/models/notification-type.md) | Required | Type of notification |
| `category` | [`NotificationCategory1`](../../doc/models/notification-category-1.md) | Required | Category of notification |
| `callbackUrl` | `string` | Required | Callback URL. Previous callback URL will be updated with latest. |
| `subscriber` | [`PartyEntity`](../../doc/models/party-entity.md) | Required | The Party who is subscribing to the notification |
| `effectiveDate` | `string \| undefined` | Optional | Effective date of notification |
| `subscriptionId` | `string \| undefined` | Optional | Subscription id of notification |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "type": "BALANCE",
  "category": "CONSENT",
  "callbackUrl": "callbackUrl6",
  "subscriber": {
    "name": "name0",
    "type": "DATA_ACCESS_PLATFORM",
    "homeUri": "homeUri4",
    "logoUri": "logoUri8",
    "registry": "FDX",
    "registeredEntityName": "registeredEntityName8",
    "registeredEntityId": "registeredEntityId0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "effectiveDate": "2021-07-15",
  "subscriptionId": "subscriptionId2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

