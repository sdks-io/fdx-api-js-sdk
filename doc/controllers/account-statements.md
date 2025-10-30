# Account Statements

```ts
const accountStatementsController = new AccountStatementsController(client);
```

## Class Name

`AccountStatementsController`

## Methods

* [Search for Account Statements](../../doc/controllers/account-statements.md#search-for-account-statements)
* [Get Account Statement](../../doc/controllers/account-statements.md#get-account-statement)


# Search for Account Statements

Get account statements. Example: GET /accounts/{accountId}/statements?startTime=value1&endTime=value2

```ts
async searchForAccountStatements(
  xFapiInteractionId: string,
  accountId: string,
  fdxApiActorType?: FdxApiActorType,
  startTime?: string,
  endTime?: string,
  offset?: string,
  limit?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AnArrayOfStatements>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AnArrayOfStatements`](../../doc/models/an-array-of-statements.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const accountId = 'accountId0';

const fdxApiActorType = FdxApiActorType.Batch;

const startTime = '2021-07-15';

const endTime = '2021-07-15';

try {
  const { result, ...httpResponse } = await accountStatementsController.searchForAccountStatements(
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
      "href": "/accounts/1111/statements?offSet=2&limit=10"
    }
  },
  "statements": [
    {
      "accountId": "10001",
      "statementId": "40004"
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


# Get Account Statement

Gets an account statement image file. Use [HTTP Accept request-header](https://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html) to specify desired content types. See ContentTypes definition for typical values

```ts
async getAccountStatement(
  xFapiInteractionId: string,
  accountId: string,
  statementId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `accountId` | `string` | Template, Required | Account Identifier |
| `statementId` | `string` | Template, Required | Statement Identifier |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const accountId = 'accountId0';

const statementId = 'statementId6';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await accountStatementsController.getAccountStatement(
    xFapiInteractionId,
    accountId,
    statementId,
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
| 400 | Statement is processing and is not yet available | [`CustomError`](../../doc/models/custom-error.md) |
| 404 | When account is present with no statements in it | [`CustomError`](../../doc/models/custom-error.md) |
| 406 | Content Type not Supported | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |

