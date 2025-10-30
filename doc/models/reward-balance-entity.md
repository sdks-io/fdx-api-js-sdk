
# Reward Balance Entity

Reward program balance

*This model accepts additional fields of type unknown.*

## Structure

`RewardBalanceEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | Name used to denominate the balance |
| `type` | [`RewardType2 \| undefined`](../../doc/models/reward-type-2.md) | Optional | The type of the reward balance - CASHBACK, MILES, POINTS |
| `balance` | `number \| undefined` | Optional | Total units available for redemption at time of download |
| `accruedYtd` | `number \| undefined` | Optional | Total units accrued in the current program year at time of download<br><br>**Constraints**: `>= 0` |
| `redeemedYtd` | `number \| undefined` | Optional | Total units redeemed in the current program year at time of download<br><br>**Constraints**: `>= 0` |
| `qualifying` | `boolean \| undefined` | Optional | Balance used for qualifying purposes<br><br>**Default**: `false` |
| `fiAttributes` | [`FiAttributeEntity[] \| undefined`](../../doc/models/fi-attribute-entity.md) | Optional | Array of FI-specific attributes |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "qualifying": false,
  "name": "name6",
  "type": "CASHBACK",
  "balance": 78.5,
  "accruedYtd": 44.46,
  "redeemedYtd": 192.66,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

