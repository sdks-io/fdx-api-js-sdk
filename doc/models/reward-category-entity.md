
# Reward Category Entity

Reward category used to calculate rewards on a transaction

*This model accepts additional fields of type unknown.*

## Structure

`RewardCategoryEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `rewardProgramId` | `string \| undefined` | Optional | Long term persistent identity of the reward program<br><br>**Constraints**: *Maximum Length*: `256` |
| `categoryName` | `string \| undefined` | Optional | Reward category name |
| `categoryId` | `string \| undefined` | Optional | Long term persistent identity of the reward category<br><br>**Constraints**: *Maximum Length*: `256` |
| `multiplier` | `number \| undefined` | Optional | Factor used to calculate rewards accrued<br><br>**Constraints**: `>= 0` |
| `description` | `string \| undefined` | Optional | Description of the reward category |
| `fiAttributes` | [`FiAttributeEntity[] \| undefined`](../../doc/models/fi-attribute-entity.md) | Optional | Array of FI-specific attributes |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "rewardProgramId": "rewardProgramId0",
  "categoryName": "categoryName4",
  "categoryId": "categoryId6",
  "multiplier": 61.1,
  "description": "description6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

