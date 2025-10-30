# Money Movement

```ts
const moneyMovementController = new MoneyMovementController(client);
```

## Class Name

`MoneyMovementController`

## Methods

* [Get Account Asset Transfer Networks](../../doc/controllers/money-movement.md#get-account-asset-transfer-networks)
* [Get Account Payment Networks](../../doc/controllers/money-movement.md#get-account-payment-networks)


# Get Account Asset Transfer Networks

...

```ts
async getAccountAssetTransferNetworks(
  xFapiInteractionId: string,
  accountId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AssetTransferNetworkList>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `accountId` | `string` | Template, Required | Account Identifier |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AssetTransferNetworkList`](../../doc/models/asset-transfer-network-list.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const accountId = 'accountId0';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await moneyMovementController.getAccountAssetTransferNetworks(
    xFapiInteractionId,
    accountId,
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
  "assetTransferNetworks": [
    {
      "identifier": "121000358",
      "identifierType": "ACCOUNT_NUMBER",
      "institutionName": "US Investments",
      "institutionId": "1234567890",
      "type": "US_ACATS",
      "jointAccount": true
    }
  ]
}
```


# Get Account Payment Networks

Get payment networks supported by the account

```ts
async getAccountPaymentNetworks(
  xFapiInteractionId: string,
  accountId: string,
  fdxApiActorType?: FdxApiActorType,
  offset?: string,
  limit?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ArrayOfAccountPaymentNetworks>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `accountId` | `string` | Template, Required | Account Identifier |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `offset` | `string \| undefined` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `limit` | `number \| undefined` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ArrayOfAccountPaymentNetworks`](../../doc/models/array-of-account-payment-networks.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const accountId = 'accountId0';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await moneyMovementController.getAccountPaymentNetworks(
    xFapiInteractionId,
    accountId,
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
  "page": {
    "totalElements": 1
  },
  "paymentNetworks": [
    {
      "bankId": "121000358",
      "identifier": "1234567890",
      "identifierType": "ACCOUNT_NUMBER",
      "type": "US_ACH",
      "transferIn": true,
      "transferOut": true,
      "transferLimits": {
        "out": {
          "day": {
            "resetsOn": "2023-08-09T00:00:00.000Z",
            "transferMaxAmount": 10000.0,
            "transferRemainingAmount": 8356.0,
            "maxOccurrence": 6,
            "remainingOccurrence": 5
          },
          "month": {
            "resetsOn": "2023-09-01T00:00:00.000Z",
            "transferMaxAmount": 50000.0,
            "transferRemainingAmount": 35200.0
          },
          "transaction": {
            "transferMaxAmount": 5000.0,
            "transferRemainingAmount": 4990.0
          }
        }
      }
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Account with id not found | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |

