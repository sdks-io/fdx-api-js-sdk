
# Sweep Security Entity

A sweep security

*This model accepts additional fields of type unknown.*

## Structure

`SweepSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currentBalance` | `number \| undefined` | Optional | Balance of funds in account |
| `availableBalance` | `number \| undefined` | Optional | Balance of funds available for use |
| `balanceAsOf` | `string \| undefined` | Optional | As-of date of balances |
| `checks` | `boolean \| undefined` | Optional | Whether or not checks can be written on the account |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "balanceAsOf": "07/15/2021 14:46:41",
  "securityCategory": "Sweep Security entity",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "currentBalance": 211.94,
  "availableBalance": 78.44,
  "checks": false
}
```

