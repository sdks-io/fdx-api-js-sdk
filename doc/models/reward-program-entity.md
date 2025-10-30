
# Reward Program Entity

Reward program detail

*This model accepts additional fields of type unknown.*

## Structure

`RewardProgramEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `rewardProgramId` | `string \| undefined` | Optional | Long term persistent identity of the reward program<br><br>**Constraints**: *Maximum Length*: `256` |
| `programName` | `string \| undefined` | Optional | Name of reward program |
| `programUrl` | `string \| undefined` | Optional | URL of reward program |
| `memberships` | [`RewardProgramMembershipEntity[] \| undefined`](../../doc/models/reward-program-membership-entity.md) | Optional | Array of reward memberships |
| `fiAttributes` | [`FiAttributeEntity[] \| undefined`](../../doc/models/fi-attribute-entity.md) | Optional | Array of FI-specific attributes |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "rewardProgramId": "rewardProgramId2",
  "programName": "programName4",
  "programUrl": "programUrl6",
  "memberships": [
    {
      "accountIds": [
        "accountIds7",
        "accountIds8"
      ],
      "customerId": "customerId6",
      "memberId": "memberId2",
      "memberNumber": "memberNumber6",
      "memberTier": "memberTier6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "accountIds": [
        "accountIds7",
        "accountIds8"
      ],
      "customerId": "customerId6",
      "memberId": "memberId2",
      "memberNumber": "memberNumber6",
      "memberTier": "memberTier6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "accountIds": [
        "accountIds7",
        "accountIds8"
      ],
      "customerId": "customerId6",
      "memberId": "memberId2",
      "memberNumber": "memberNumber6",
      "memberTier": "memberTier6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "fiAttributes": [
    {
      "name": "name6",
      "value": "value8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

