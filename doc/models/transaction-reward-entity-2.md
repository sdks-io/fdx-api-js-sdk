
# Transaction Reward Entity 2

Rewards earned with this transaction

*This model accepts additional fields of type unknown.*

## Structure

`TransactionRewardEntity2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `categoryId` | `string \| undefined` | Optional | Long term persistent identity of the reward category. This ID is mapped to a category definition returned by calling the getRewardProgramCategories operation<br><br>**Constraints**: *Maximum Length*: `256` |
| `accrued` | `number \| undefined` | Optional | Reward units accrued on this transaction |
| `adjusted` | `number \| undefined` | Optional | Reward units adjusted on this transaction |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "categoryId": "categoryId2",
  "accrued": 131.76,
  "adjusted": 128.82,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

