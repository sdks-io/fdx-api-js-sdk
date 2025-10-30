# Reward Program Information

```ts
const rewardProgramInformationController = new RewardProgramInformationController(client);
```

## Class Name

`RewardProgramInformationController`

## Methods

* [Search Reward Programs](../../doc/controllers/reward-program-information.md#search-reward-programs)
* [Get Reward Program](../../doc/controllers/reward-program-information.md#get-reward-program)


# Search Reward Programs

Query all reward programs

```ts
async searchRewardPrograms(
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  offset?: string,
  limit?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RewardProgramsEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `offset` | `string \| undefined` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `limit` | `number \| undefined` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RewardProgramsEntity`](../../doc/models/reward-programs-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await rewardProgramInformationController.searchRewardPrograms(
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
  "rewardPrograms": [
    {
      "programName": "Marriott Bonvoy",
      "rewardProgramId": "4FRCCQvGW0GZEMtsOQWlkQ",
      "programUrl": "https://www.marriott.com/loyalty.mi",
      "memberships": [
        {
          "accountIds": [
            "af0f8e58-9649-4c29-bab2-0295d522cd6f",
            "e75e31eb-bf04-4d87-9f20-4554f63a639e"
          ],
          "businessOrConsumer": "CONSUMER",
          "customerId": "kBA5C3d7cBK9DuRngsQRwt6Ydo80bjYDR7n4O5yCKshizuS7hOZJ4cAevBne",
          "memberId": "5ee28848b4f242a6b7a41e0daa03a824",
          "memberNumber": "1783949940",
          "memberTier": "Gold",
          "balances": [
            {
              "name": "Points",
              "type": "POINTS",
              "balance": 900,
              "accruedYtd": 1000,
              "redeemedYtd": 200,
              "qualifying": false
            },
            {
              "name": "Promotional",
              "type": "POINTS",
              "balance": 900,
              "accrued": 1000,
              "redeemed": 200,
              "qualifying": false
            }
          ]
        }
      ]
    },
    {
      "programName": "United MileagePlus®",
      "rewardProgramId": "GY4cHWCPxkqgkY61h4BKdQ",
      "programUrl": "https://www.united.com/en/us/fly/mileageplus.html",
      "memberships": [
        {
          "accountIds": [
            "b4ef4572-452d-41bd-9d2d-1b29dafe63f0"
          ],
          "businessOrConsumer": "BUSINESS",
          "customerId": "kBA5C3d7cBK9DuRngsQRwt6Ydo80bjYDR7n4O5yCKshizuS7hOZJ4cAevBne",
          "memberId": "b6b319dd3e2c4592847ad6ee32d518bc",
          "memberNumber": "9394970669",
          "balances": [
            {
              "name": "Miles",
              "type": "MILES",
              "balance": 900,
              "accrued": 1000,
              "redeemed": 200,
              "qualifying": false
            }
          ]
        }
      ]
    },
    {
      "programName": "Starbucks Rewards",
      "rewardProgramId": "iqOtPUEYb0Go6SCL8As4fQ",
      "programUrl": "https://www.starbucks.com/rewards",
      "memberships": [
        {
          "accountIds": [
            "89cf3262-ff38-4f6a-afbc-aafc50cac751"
          ],
          "businessOrConsumer": "CONSUMER",
          "customerId": "kBA5C3d7cBK9DuRngsQRwt6Ydo80bjYDR7n4O5yCKshizuS7hOZJ4cAevBne",
          "memberId": "95c1aeacd85e4783950a9c2d6e76efa9",
          "memberNumber": "7417973194",
          "balances": [
            {
              "name": "Stars",
              "type": "POINTS",
              "balance": 900,
              "accrued": 1000,
              "redeemed": 200,
              "qualifying": false
            }
          ]
        }
      ]
    }
  ]
}
```


# Get Reward Program

Get a specific reward program

```ts
async getRewardProgram(
  xFapiInteractionId: string,
  rewardProgramId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RewardProgramEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `rewardProgramId` | `string` | Template, Required | Reward Program Identifier |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RewardProgramEntity`](../../doc/models/reward-program-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const rewardProgramId = 'rewardProgramId6';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await rewardProgramInformationController.getRewardProgram(
    xFapiInteractionId,
    rewardProgramId,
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
  "programName": "Discover Cashback Bonus",
  "rewardProgramId": "ywX9ME0FXUa6Mtj0xkOgtA",
  "programUrl": "https://www.discover.com/credit-cards/cashback-bonus/",
  "memberships": [
    {
      "accountIds": [
        "af0f8e58-9649-4c29-bab2-0295d522cd6f",
        "e75e31eb-bf04-4d87-9f20-4554f63a639e"
      ],
      "businessOrConsumer": "CONSUMER",
      "customerId": "kBA5C3d7cBK9DuRngsQRwt6Ydo80bjYDR7n4O5yCKshizuS7hOZJ4cAevBne",
      "memberId": "b0a853a278804e1694d3104709cbfb58",
      "memberNumber": "6137299224",
      "memberTier": "Gold",
      "balances": [
        {
          "name": "Cashback",
          "type": "CASHBACK",
          "balance": 101.95,
          "accruedYtd": 4500.1,
          "redeemedYtd": 234.45,
          "qualifying": false
        },
        {
          "name": "Cashback Match",
          "type": "CASHBACK",
          "balance": 401.95,
          "accruedYtd": 500.1,
          "redeemedYtd": 134.45,
          "qualifying": false
        }
      ]
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Reward program Id not found | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |

