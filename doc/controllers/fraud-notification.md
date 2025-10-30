# Fraud Notification

```ts
const fraudNotificationController = new FraudNotificationController(client);
```

## Class Name

`FraudNotificationController`


# Report Suspected Fraud Incident

Notify Data Provider of suspected fraud

```ts
async reportSuspectedFraudIncident(
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  body?: SuspectedFraudIncidentEntity,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`SuspectedFraudIncidentEntity \| undefined`](../../doc/models/suspected-fraud-incident-entity.md) | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const body: SuspectedFraudIncidentEntity = {
  type: 'RISK',
  suspectedIncidentId: '0a318518-ca16-4e66-be76-865a632ea771',
  reporter: {
    name: 'ABC Inc',
    type: PartyType.DataAccessPlatform,
    homeUri: 'http://example.com',
    logoUri: 'http://example.com',
    registry: Registry.Fdx,
    registeredEntityName: 'ABC',
    registeredEntityId: 'ABC123',
  },
};

try {
  const { result, ...httpResponse } = await fraudNotificationController.reportSuspectedFraudIncident(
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

