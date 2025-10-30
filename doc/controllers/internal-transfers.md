# Internal Transfers

```ts
const internalTransfersController = new InternalTransfersController(client);
```

## Class Name

`InternalTransfersController`

## Methods

* [Search for Transfers](../../doc/controllers/internal-transfers.md#search-for-transfers)
* [Request Account Transfer](../../doc/controllers/internal-transfers.md#request-account-transfer)
* [Get Transfer](../../doc/controllers/internal-transfers.md#get-transfer)
* [Cancel Transfer](../../doc/controllers/internal-transfers.md#cancel-transfer)


# Search for Transfers

Search for transfers

```ts
async searchForTransfers(
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  updatedSince?: string,
  offset?: string,
  limit?: number,
  searchStartTransferDate?: string,
  searchEndTransferDate?: string,
  searchFromAccountIds?: string[],
  searchToAccountIds?: string[],
  searchStatuses?: PaymentStatus[],
  searchTransferIds?: string[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<TransfersEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `updatedSince` | `string \| undefined` | Query, Optional | Return items that have been created or updated since the nextUpdateId<br><br>**Constraints**: *Maximum Length*: `256` |
| `offset` | `string \| undefined` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `limit` | `number \| undefined` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |
| `searchStartTransferDate` | `string \| undefined` | Query, Optional | Start time for use in retrieval of transfers by transfer date |
| `searchEndTransferDate` | `string \| undefined` | Query, Optional | End time for use in retrieval of transfers by transfer date |
| `searchFromAccountIds` | `string[] \| undefined` | Query, Optional | Search for transfers by source account |
| `searchToAccountIds` | `string[] \| undefined` | Query, Optional | Search for transfers by source account |
| `searchStatuses` | [`PaymentStatus[] \| undefined`](../../doc/models/payment-status.md) | Query, Optional | Search for transfers by source account |
| `searchTransferIds` | `string[] \| undefined` | Query, Optional | Search for transfers by id |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TransfersEntity`](../../doc/models/transfers-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const fdxApiActorType = FdxApiActorType.Batch;

const searchStartTransferDate = '2021-07-15';

const searchEndTransferDate = '2021-07-15';

try {
  const { result, ...httpResponse } = await internalTransfersController.searchForTransfers(
    xFapiInteractionId,
    fdxApiActorType,
    undefined,
    undefined,
    undefined,
    searchStartTransferDate,
    searchEndTransferDate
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
| 400 | Start or end date value is not in the ISO 8601 format | [`CustomError`](../../doc/models/custom-error.md) |
| 404 | Data not found for request parameters | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Request Account Transfer

Create a transfer between accounts

```ts
async requestAccountTransfer(
  xFapiInteractionId: string,
  idempotencyKey: string,
  fdxApiActorType?: FdxApiActorType,
  body?: TransferForCreateEntity1,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TransferEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `idempotencyKey` | `string` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`TransferForCreateEntity1 \| undefined`](../../doc/models/transfer-for-create-entity-1.md) | Body, Optional | Data of the transfer request |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TransferEntity`](../../doc/models/transfer-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const idempotencyKey = 'idempotency-key4';

const body: TransferForCreateEntity1 = {
  transferId: 'MY-TRANSFER-ID',
  fromAccountId: 'ACCOUNT-123',
  toAccountId: 'ACCOUNT-456',
  amount: 100,
  memo: 'FDX Transfer Example',
  paymentDetails: {
    principalAmount: 75,
    interestAmount: 10,
    insuranceAmount: 5,
    escrowAmount: 5,
    pmiAmount: 5,
    feesAmount: 0,
  },
};

try {
  const { result, ...httpResponse } = await internalTransfersController.requestAccountTransfer(
    xFapiInteractionId,
    idempotencyKey,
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
  "transferId": "MY-TRANSFER-ID",
  "fromAccountId": "ACCOUNT-123",
  "toAccountId": "ACCOUNT-456",
  "amount": 100,
  "memo": "FDX Transfer Example",
  "paymentDetails": {
    "principalAmount": 75,
    "interestAmount": 10,
    "insuranceAmount": 5,
    "escrowAmount": 5,
    "pmiAmount": 5,
    "feesAmount": 0
  },
  "referenceId": "FI-TRANSFER-ID",
  "status": "SCHEDULED",
  "transferTime": "2021-03-14T13:15:30.751Z"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Source account does not have sufficient funds | [`CustomError`](../../doc/models/custom-error.md) |
| 401 | Account not authorized for transfer | [`CustomError`](../../doc/models/custom-error.md) |
| 404 | Requested transfer is invalid | [`CustomError`](../../doc/models/custom-error.md) |
| 409 | Duplicate transfer request | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Get Transfer

Get a transfer been accounts

```ts
async getTransfer(
  xFapiInteractionId: string,
  transferId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TransferEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `transferId` | `string` | Template, Required | Transfer identifier |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TransferEntity`](../../doc/models/transfer-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const transferId = 'transferId8';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await internalTransfersController.getTransfer(
    xFapiInteractionId,
    transferId,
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
  "transferId": "MY-TRANSFER-ID",
  "fromAccountId": "ACCOUNT-123",
  "toAccountId": "ACCOUNT-456",
  "amount": 100,
  "memo": "FDX Transfer Example",
  "paymentDetails": {
    "principalAmount": 75,
    "interestAmount": 10,
    "insuranceAmount": 5,
    "escrowAmount": 5,
    "pmiAmount": 5,
    "feesAmount": 0
  },
  "referenceId": "FI-TRANSFER-ID",
  "status": "SCHEDULED",
  "transferTime": "2021-03-14T13:15:30.751Z"
}
```


# Cancel Transfer

Cancel a transfer between accounts

```ts
async cancelTransfer(
  xFapiInteractionId: string,
  transferId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TransferEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `transferId` | `string` | Template, Required | Transfer identifier |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TransferEntity`](../../doc/models/transfer-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const transferId = 'transferId8';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await internalTransfersController.cancelTransfer(
    xFapiInteractionId,
    transferId,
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
  "transferId": "MY-TRANSFER-ID",
  "fromAccountId": "ACCOUNT-123",
  "toAccountId": "ACCOUNT-456",
  "amount": 100,
  "memo": "FDX Transfer Example",
  "paymentDetails": {
    "principalAmount": 75,
    "interestAmount": 10,
    "insuranceAmount": 5,
    "escrowAmount": 5,
    "pmiAmount": 5,
    "feesAmount": 0
  },
  "referenceId": "FI-TRANSFER-ID",
  "status": "SCHEDULED",
  "transferTime": "2021-03-14T13:15:30.751Z"
}
```

