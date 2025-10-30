# Account Transactions

```ts
const accountTransactionsController = new AccountTransactionsController(client);
```

## Class Name

`AccountTransactionsController`

## Methods

* [Get Account Transaction Images](../../doc/controllers/account-transactions.md#get-account-transaction-images)
* [Search for Account Transactions](../../doc/controllers/account-transactions.md#search-for-account-transactions)


# Get Account Transaction Images

Get account transaction image

```ts
async getAccountTransactionImages(
  xFapiInteractionId: string,
  accountId: string,
  imageId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `accountId` | `string` | Template, Required | Account Identifier |
| `imageId` | `string` | Template, Required | Image Identifier |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const accountId = 'accountId0';

const imageId = 'imageId4';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await accountTransactionsController.getAccountTransactionImages(
    xFapiInteractionId,
    accountId,
    imageId,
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
| 404 | Account or image with id not found | [`CustomError`](../../doc/models/custom-error.md) |
| 406 | Content Type not Supported | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Search for Account Transactions

Search for account transactions. Example: /accounts/{accountId}/transactions?startTime=value1&endTime=value2

```ts
async searchForAccountTransactions(
  xFapiInteractionId: string,
  accountId: string,
  fdxApiActorType?: FdxApiActorType,
  startTime?: string,
  endTime?: string,
  offset?: string,
  limit?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TransactionsEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `accountId` | `string` | Template, Required | Account Identifier |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `startTime` | `string \| undefined` | Query, Optional | Start time for use in retrieval of elements (ISO 8601) |
| `endTime` | `string \| undefined` | Query, Optional | End time for use in retrieval of elements (ISO 8601) |
| `offset` | `string \| undefined` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `limit` | `number \| undefined` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TransactionsEntity`](../../doc/models/transactions-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const accountId = 'accountId0';

const fdxApiActorType = FdxApiActorType.Batch;

const startTime = '2021-07-15';

const endTime = '2021-07-15';

try {
  const { result, ...httpResponse } = await accountTransactionsController.searchForAccountTransactions(
    xFapiInteractionId,
    accountId,
    fdxApiActorType,
    startTime,
    endTime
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
  "page": {
    "nextOffset": "2",
    "total": 3
  },
  "links": {
    "next": {
      "href": "/accounts/33333/transactions?offSet=2&limit=10"
    }
  },
  "transactions": [
    {
      "accountCategory": "DEPOSIT_ACCOUNT",
      "accountId": "10001",
      "transactionId": "20002",
      "postedTimestamp": "2017-11-05T13:15:30.751Z",
      "description": "Direct deposit from XYZ Corp",
      "debitCreditMemo": "CREDIT",
      "amount": 1200.42,
      "payee": "XYZ Corp"
    },
    {
      "accountCategory": "DEPOSIT_ACCOUNT",
      "accountId": "10001",
      "transactionId": "20002",
      "postedTimestamp": "2017-11-05T13:15:31.751Z",
      "description": "Withdrawal from ATM",
      "debitCreditMemo": "DEBIT",
      "amount": 1200.42,
      "payee": "Account Owner"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Start or end date value is not in the ISO 8601 format | [`CustomError`](../../doc/models/custom-error.md) |
| 404 | Account with id not found | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |

