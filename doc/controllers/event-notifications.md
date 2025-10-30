# Event Notifications

```ts
const eventNotificationsController = new EventNotificationsController(client);
```

## Class Name

`EventNotificationsController`

## Methods

* [Create Notification Subscription](../../doc/controllers/event-notifications.md#create-notification-subscription)
* [Get Notification Subscription](../../doc/controllers/event-notifications.md#get-notification-subscription)
* [Delete Notification Subscription](../../doc/controllers/event-notifications.md#delete-notification-subscription)
* [Publish Notification](../../doc/controllers/event-notifications.md#publish-notification)
* [Get Notifications](../../doc/controllers/event-notifications.md#get-notifications)


# Create Notification Subscription

Creates notification subscription entry on the server

```ts
async createNotificationSubscription(
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  body?: NotificationSubscriptionEntity,
  requestOptions?: RequestOptions
): Promise<ApiResponse<NotificationSubscriptionEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`NotificationSubscriptionEntity \| undefined`](../../doc/models/notification-subscription-entity.md) | Body, Optional | Notification subscription |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`NotificationSubscriptionEntity`](../../doc/models/notification-subscription-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const body: NotificationSubscriptionEntity = {
  type: NotificationType.ConsentRevoked,
  category: NotificationCategory1.Consent,
  callbackUrl: 'https://abc.com/notification',
  subscriber: {
    name: 'ABC Inc',
    type: PartyType.DataAccessPlatform,
    homeUri: 'https://abc.com/logo',
    logoUri: 'https://abc.com/logo',
    registry: Registry.Fdx,
    registeredEntityName: 'ABC',
    registeredEntityId: 'ABC123',
  },
  effectiveDate: '2021-11-24',
  subscriptionId: 'GUID-SubscriptionId1',
};

try {
  const { result, ...httpResponse } = await eventNotificationsController.createNotificationSubscription(
    xFapiInteractionId,
    undefined,
    body
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response *(as JSON)*

```json
{
  "type": "CONSENT_REVOKED",
  "category": "CONSENT",
  "callbackUrl": "https://abc.com/notification",
  "subscriber": {
    "name": "ABC Inc",
    "type": "DATA_ACCESS_PLATFORM",
    "homeUri": "https://abc.com/logo",
    "logoUri": "https://abc.com/logo",
    "registry": "FDX",
    "registeredEntityName": "ABC",
    "registeredEntityId": "ABC123"
  },
  "effectiveDate": "2021-11-24",
  "subscriptionId": "GUID-SubscriptionId2"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Input sent by client does not satisfy API specification | [`CustomError`](../../doc/models/custom-error.md) |
| 401 | Request lacks valid authentication credentials for the target resource | [`CustomError`](../../doc/models/custom-error.md) |
| 405 | Method Not Allowed | [`CustomError`](../../doc/models/custom-error.md) |
| 429 | Too Many Requests | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Get Notification Subscription

Call to get notification subscription

```ts
async getNotificationSubscription(
  xFapiInteractionId: string,
  subscriptionId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<NotificationSubscriptionEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `subscriptionId` | `string` | Template, Required | ID of notification subscription<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`NotificationSubscriptionEntity`](../../doc/models/notification-subscription-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const subscriptionId = 'subscriptionId0';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await eventNotificationsController.getNotificationSubscription(
    xFapiInteractionId,
    subscriptionId,
    fdxApiActorType
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response *(as JSON)*

```json
{
  "type": "CONSENT_REVOKED",
  "category": "CONSENT",
  "callbackUrl": "https://abc.com/notification",
  "subscriber": {
    "name": "ABC Inc",
    "type": "DATA_ACCESS_PLATFORM",
    "homeUri": "https://abc.com/logo",
    "logoUri": "https://abc.com/logo",
    "registry": "FDX",
    "registeredEntityName": "ABC",
    "registeredEntityId": "ABC123"
  },
  "effectiveDate": "2021-11-24",
  "subscriptionId": "GUID-SubscriptionId2"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Input sent by client does not satisfy API specification | [`CustomError`](../../doc/models/custom-error.md) |
| 401 | Request lacks valid authentication credentials for the target resource | [`CustomError`](../../doc/models/custom-error.md) |
| 405 | Method Not Allowed | [`CustomError`](../../doc/models/custom-error.md) |
| 429 | Too Many Requests | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Delete Notification Subscription

Delete a notification subscription

```ts
async deleteNotificationSubscription(
  xFapiInteractionId: string,
  subscriptionId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `subscriptionId` | `string` | Template, Required | ID of notification subscription<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const subscriptionId = 'subscriptionId0';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await eventNotificationsController.deleteNotificationSubscription(
    xFapiInteractionId,
    subscriptionId,
    fdxApiActorType
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`CustomError`](../../doc/models/custom-error.md) |
| 401 | Request lacks valid authentication credentials for the target resource | [`CustomError`](../../doc/models/custom-error.md) |
| 405 | Method Not Allowed | [`CustomError`](../../doc/models/custom-error.md) |
| 429 | Too Many Requests | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Publish Notification

Publish Notification

```ts
async publishNotification(
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  body?: NotificationEntity,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`NotificationEntity \| undefined`](../../doc/models/notification-entity.md) | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const body: NotificationEntity = {
  notificationId: 'req123456-GUID',
  type: NotificationType.ConsentRevoked,
  sentOn: '2021-07-15T14:46:41.375Z',
  category: NotificationCategory1.Security,
  publisher: {
    name: 'XYZ Inc',
    type: PartyType.DataAccessPlatform,
    homeUri: 'http://example.com',
    logoUri: 'http://example.com',
    registry: Registry.Fdx,
    registeredEntityName: 'XYZ',
    registeredEntityId: 'xyz1234',
  },
  notificationPayload: {
    id: 'ConsentID-1',
    idType: NotificationPayloadIdType2.Consent,
    customFields: {
      name: 'INITIATOR',
      value: 'INDIVIDUAL',
    },
  },
  severity: NotificationSeverity2.Emergency,
  priority: NotificationPriority2.High,
  subscriber: {
    name: 'ABC Inc',
    type: PartyType.DataAccessPlatform,
    homeUri: 'http://example.com',
    logoUri: 'http://example.com',
    registry: Registry.Fdx,
    registeredEntityName: 'ABC',
    registeredEntityId: 'ABC123',
  },
  url: {
    href: 'https://api.xyz.com/fdx/v6/consents/ConsentID-1/revocation',
    action: HttpActionType.Get,
    rel: 'consent',
    types: [
      ContentTypes.EnumApplicationjson
    ],
  },
};

try {
  const { result, ...httpResponse } = await eventNotificationsController.publishNotification(
    xFapiInteractionId,
    undefined,
    body
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 405 | Method Not Allowed | [`CustomError`](../../doc/models/custom-error.md) |
| 429 | Too Many Requests | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Get Notifications

Get Notifications

```ts
async getNotifications(
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  limit?: number,
  offset?: string,
  dataRecipientId?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<NotificationsEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `limit` | `number \| undefined` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |
| `offset` | `string \| undefined` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `dataRecipientId` | `string \| undefined` | Query, Optional | ID of Data Recipient (DR), omit for all DRs of a Data Access Platform<br><br>**Constraints**: *Maximum Length*: `256` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`NotificationsEntity`](../../doc/models/notifications-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await eventNotificationsController.getNotifications(
    xFapiInteractionId,
    fdxApiActorType
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response *(as JSON)*

```json
{
  "notifications": [
    {
      "notificationId": "0a318518-ca16-4e66-1234",
      "type": "RISK",
      "sentOn": "2021-07-15T14:46:41.375Z",
      "category": "FRAUD",
      "severity": "EMERGENCY",
      "priority": "HIGH",
      "publisher": {
        "name": "XYZ Inc",
        "type": "DATA_ACCESS_PLATFORM",
        "homeUri": "http://example.com",
        "logoUri": "http://example.com",
        "registry": "FDX",
        "registeredEntityName": "XYZ",
        "registeredEntityId": "xyz1234"
      },
      "subscriber": {
        "name": "ABC Inc",
        "type": "DATA_ACCESS_PLATFORM",
        "homeUri": "http://example.com",
        "logoUri": "http://example.com",
        "registry": "FDX",
        "registeredEntityName": "ABC",
        "registeredEntityId": "ABC123"
      },
      "notificationPayload": {
        "id": "0a318518-ca16-4e66-be76-865a632ea771",
        "idType": "ACCOUNT"
      },
      "url": {
        "href": "https://api.xyz.com/fdx/v4/notifications?dataRecipientId=FIREFLY",
        "action": "GET",
        "rel": "notification",
        "types": [
          "application/json"
        ]
      }
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 405 | Method Not Allowed | [`CustomError`](../../doc/models/custom-error.md) |
| 429 | Too Many Requests | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |

