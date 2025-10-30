# User Consent

```ts
const userConsentController = new UserConsentController(client);
```

## Class Name

`UserConsentController`

## Methods

* [Get Consent Grant](../../doc/controllers/user-consent.md#get-consent-grant)
* [Revoke Consent Grant](../../doc/controllers/user-consent.md#revoke-consent-grant)
* [Get Consent Revocation](../../doc/controllers/user-consent.md#get-consent-revocation)


# Get Consent Grant

Get a Consent Grant

```ts
async getConsentGrant(
  consentId: string,
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConsentGrantEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `consentId` | `string` | Template, Required | Consent Identifier<br><br>**Constraints**: *Maximum Length*: `256` |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConsentGrantEntity`](../../doc/models/consent-grant-entity.md).

## Example Usage

```ts
const consentId = '9585694d3ae58863';

const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await userConsentController.getConsentGrant(
    consentId,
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
  "id": "9585694d3ae58863",
  "status": "ACTIVE",
  "parties": [
    {
      "name": "Seedling App",
      "type": "DATA_RECIPIENT",
      "homeUri": "https://www.seedling.com",
      "logoUri": "https://www.seedling.com/assets/seedling-logo.png",
      "registry": "FDX",
      "registeredEntityName": "Oak Tree Holdings, Inc",
      "registeredEntityId": "5493001052I34KDC1O18"
    },
    {
      "name": "Midwest Primary Bank, NA",
      "type": "DATA_PROVIDER",
      "homeUri": "https://www.midwest.com",
      "logoUri": "https://www.midwest.com/81d88112572c.jpg",
      "registry": "GLEIF",
      "registeredEntityName": "Midwest Primary Bank, NA",
      "registeredEntityId": "549300ATG070THRDJ595"
    }
  ],
  "createdTime": "2021-07-03T21:28:10.375Z",
  "expirationTime": "2021-07-03T22:28:10.374Z",
  "durationType": "ONE_TIME",
  "lookbackPeriod": 60,
  "resources": [
    {
      "resourceType": "ACCOUNT",
      "resourceId": "b14e1e714693bc00",
      "dataClusters": [
        "ACCOUNT_DETAILED",
        "TRANSACTIONS",
        "STATEMENTS"
      ]
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Request lacks valid authentication credentials for the target resource | [`CustomError`](../../doc/models/custom-error.md) |
| 404 | Data not found for request parameters | [`CustomError`](../../doc/models/custom-error.md) |


# Revoke Consent Grant

Revoke a Consent Grant

```ts
async revokeConsentGrant(
  consentId: string,
  xFapiInteractionId: string,
  body: ConsentRevocationRequestEntity,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `consentId` | `string` | Template, Required | Consent Identifier<br><br>**Constraints**: *Maximum Length*: `256` |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `body` | [`ConsentRevocationRequestEntity`](../../doc/models/consent-revocation-request-entity.md) | Body, Required | Reason and initiator of revocation |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const consentId = '9585694d3ae58863';

const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const body: ConsentRevocationRequestEntity = {
  reason: ConsentUpdateReason1.BusinessRule,
  initiator: PartyType2.DataAccessPlatform,
};

try {
  const { result, ...httpResponse } = await userConsentController.revokeConsentGrant(
    consentId,
    xFapiInteractionId,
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
| 400 | Input sent by client does not satisfy API specification | [`CustomError`](../../doc/models/custom-error.md) |
| 401 | Request lacks valid authentication credentials for the target resource | [`CustomError`](../../doc/models/custom-error.md) |
| 403 | Forbidden, server understands the request but refuses to authorize it | [`CustomError`](../../doc/models/custom-error.md) |
| 404 | Data not found for request parameters | [`CustomError`](../../doc/models/custom-error.md) |
| 409 | Conflict with current state of target resource | [`CustomError`](../../doc/models/custom-error.md) |


# Get Consent Revocation

Retrieve Consent Revocation record

```ts
async getConsentRevocation(
  consentId: string,
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConsentRevocationListEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `consentId` | `string` | Template, Required | Consent Identifier<br><br>**Constraints**: *Maximum Length*: `256` |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConsentRevocationListEntity`](../../doc/models/consent-revocation-list-entity.md).

## Example Usage

```ts
const consentId = '9585694d3ae58863';

const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await userConsentController.getConsentRevocation(
    consentId,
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

