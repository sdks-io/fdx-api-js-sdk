# Account Information

```ts
const accountInformationController = new AccountInformationController(client);
```

## Class Name

`AccountInformationController`

## Methods

* [Search for Accounts](../../doc/controllers/account-information.md#search-for-accounts)
* [Get Account](../../doc/controllers/account-information.md#get-account)


# Search for Accounts

Return information for all of the customer's consented accounts or just those accounts identified in the `accountIds` request parameter. Use `ResultTypeQuery` parameter value of `lightweight` to retrieve minimal descriptive information and the `accountId` for each account. The `accountId` can then be used in the `getAccount` operation's path `/accounts/{accountId}` to retrieve full details about each account

```ts
async searchForAccounts(
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  accountIds?: string[],
  startTime?: string[],
  endTime?: string[],
  resultType?: ResultType,
  offset?: string,
  limit?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AccountsEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `accountIds` | `string[] \| undefined` | Query, Optional | Comma separated list of account ids |
| `startTime` | `string[] \| undefined` | Query, Optional | Start time for use in retrieval of transactions |
| `endTime` | `string[] \| undefined` | Query, Optional | End time for use in retrieval of transactions |
| `resultType` | [`ResultType \| undefined`](../../doc/models/result-type.md) | Query, Optional | Flag to indicate if you want a lightweight array of metadata (AccountDescriptor or Tax or Operations) or full item details (Account or a Tax subclass or Availability details). If set to 'lightweight', should only return the fields associated with the metadata entity. This field is not required, defaults to lightweight<br><br>**Default**: `ResultType.Lightweight` |
| `offset` | `string \| undefined` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `limit` | `number \| undefined` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AccountsEntity`](../../doc/models/accounts-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const fdxApiActorType = FdxApiActorType.Batch;

const resultType = ResultType.Lightweight;

try {
  const { result, ...httpResponse } = await accountInformationController.searchForAccounts(
    xFapiInteractionId,
    fdxApiActorType,
    undefined,
    undefined,
    undefined,
    resultType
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
      "href": "/accounts?offSet=2&limit=10"
    }
  },
  "accounts": [
    {
      "accountCategory": "DEPOSIT_ACCOUNT",
      "accountId": "10001",
      "nickname": "My Checking Acc XXXX3223",
      "status": "OPEN",
      "balanceAsOf": "2017-11-05T13:15:30.751Z",
      "currentBalance": 13300.35,
      "openingDayBalance": 500
    },
    {
      "accountCategory": "DEPOSIT_ACCOUNT",
      "accountId": "10002",
      "nickname": "My Checking Acc XXXX4443",
      "status": "OPEN",
      "balanceAsOf": "2017-11-05T13:15:30.751Z",
      "currentBalance": 332.22,
      "openingDayBalance": 100.0
    },
    {
      "accountCategory": "LOAN_ACCOUNT",
      "accountId": "20001",
      "nickname": "My Mortgage Acc XXXX9979",
      "status": "OPEN",
      "balanceAsOf": "2017-11-05T13:15:30.751Z",
      "principalBalance": 133000.35,
      "loanTerm": 30,
      "nextPaymentDate": "2017-12-01",
      "nextPaymentAmount": 2333.32
    }
  ]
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


# Get Account

Retrieve full details about the account identified by `{accountId}` parameter

```ts
async getAccount(
  xFapiInteractionId: string,
  accountId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AccountWithDetails>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `accountId` | `string` | Template, Required | Account Identifier |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `AccountWithDetails`.

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const accountId = 'accountId0';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await accountInformationController.getAccount(
    xFapiInteractionId,
    accountId,
    fdxApiActorType
  );
  if (AccountWithDetails.isAnnuityAccountEntity(result)) {
      // Use the result narrowed down to AnnuityAccountEntity type.
  } else if (AccountWithDetails.isCommercialAccountEntity(result)) {
      // Use the result narrowed down to CommercialAccountEntity type.
  } else if (AccountWithDetails.isDepositAccountEntity(result)) {
      // Use the result narrowed down to DepositAccountEntity type.
  } else if (AccountWithDetails.isDigitalWalletAccountEntity(result)) {
      // Use the result narrowed down to DigitalWalletAccountEntity type.
  } else if (AccountWithDetails.isInsuranceAccountEntity(result)) {
      // Use the result narrowed down to InsuranceAccountEntity type.
  } else if (AccountWithDetails.isInvestmentAccountEntity(result)) {
      // Use the result narrowed down to InvestmentAccountEntity type.
  } else if (AccountWithDetails.isLineOfCreditAccountEntity(result)) {
      // Use the result narrowed down to LineOfCreditAccountEntity type.
  } else if (AccountWithDetails.isLoanAccountEntity(result)) {
      // Use the result narrowed down to LoanAccountEntity type.
  } else {
      // result is narrowed down to type 'never'.
  }
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response

```
{
  "accountCategory": "LOAN_ACCOUNT",
  "accountId": "12345678",
  "accountType": "LOAN",
  "displayName": "XXXXX4567",
  "status": "OPEN",
  "description": "30 Year Mortgage",
  "nickname": "My Home Mortgage",
  "currency": {
    "currencyCode": "USD"
  },
  "interestRate": 4,
  "loanTerm": 0,
  "totalNumberOfPayments": 0
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Account with id not found | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |

