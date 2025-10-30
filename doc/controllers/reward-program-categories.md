# Reward Program Categories

```ts
const rewardProgramCategoriesController = new RewardProgramCategoriesController(client);
```

## Class Name

`RewardProgramCategoriesController`


# Get Reward Program Categories

Get reward categories

```ts
async getRewardProgramCategories(
  xFapiInteractionId: string,
  rewardProgramId: string,
  fdxApiActorType?: FdxApiActorType,
  offset?: string,
  limit?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RewardCategoriesEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `rewardProgramId` | `string` | Template, Required | Reward Program Identifier |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `offset` | `string \| undefined` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `limit` | `number \| undefined` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RewardCategoriesEntity`](../../doc/models/reward-categories-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const rewardProgramId = 'rewardProgramId6';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await rewardProgramCategoriesController.getRewardProgramCategories(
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
  "categories": [
    {
      "categoryName": "Amusement Park",
      "categoryId": 100,
      "multiplier": 1,
      "description": "The Amusement Park category, including zoos, circuses and aquariums, covers establishments that operate parks or carnivals and offer mechanical rides and games and/or live animal shows."
    },
    {
      "categoryName": "Dining/Restaurant",
      "categoryId": 101,
      "multiplier": 2,
      "description": "Merchants in the Dining/Restaurant category range from fast food restaurants to fine dining establishments. They fall into the Dining category if they primarily prepare food and drinks for immediate consumption on the premises or for take-out. Dining merchants include bars, cocktail lounges, nightclubs, taverns and fast-food restaurants. Some merchants that sell food and drinks are located within larger establishments that sell other goods and services and may not be not included in this category. For example a department store or hotel restaurant, theme park cafes or discount store food counter would not be categorized under Dining."
    },
    {
      "categoryName": "Entertainment",
      "categoryId": 102,
      "multiplier": 2,
      "description": "Entertainment includes purchases made at sports promoters, movie theaters, theatrical promoters, amusement parks, tourist attractions, record stores and video rentals."
    },
    {
      "categoryName": "Hotels",
      "categoryId": 103,
      "multiplier": 5,
      "description": "Hotels include businesses that provide sleeping or meeting room accommodations. Some goods and services that appear on a hotel bill are included. Often restaurants in hotels are categorized as a hotel purchase."
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Request is invalid | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |

