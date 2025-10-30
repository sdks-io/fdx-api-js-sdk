
# Reward Program Membership Entity

Details of a single membership in a reward programs

*This model accepts additional fields of type unknown.*

## Structure

`RewardProgramMembershipEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountIds` | `string[] \| undefined` | Optional | accountIds associated to the reward program<br><br>**Constraints**: *Unique Items Required*, *Maximum Length*: `256` |
| `customerId` | `string \| undefined` | Optional | Long-term persistent identity of the associated Customer<br><br>**Constraints**: *Maximum Length*: `256` |
| `memberId` | `string \| undefined` | Optional | Long term persistent identity of the program member<br><br>**Constraints**: *Maximum Length*: `256` |
| `memberNumber` | `string \| undefined` | Optional | Reward program membership number |
| `memberTier` | `string \| undefined` | Optional | If the reward program is tiered, member's current tier |
| `businessOrConsumer` | [`BusinessOrConsumerType1 \| undefined`](../../doc/models/business-or-consumer-type-1.md) | Optional | BUSINESS or CONSUMER membership |
| `balances` | [`RewardBalanceEntity[] \| undefined`](../../doc/models/reward-balance-entity.md) | Optional | Array of balances<br><br>**Constraints**: *Minimum Items*: `1` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "accountIds": [
    "accountIds1"
  ],
  "customerId": "customerId0",
  "memberId": "memberId6",
  "memberNumber": "memberNumber0",
  "memberTier": "memberTier0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

