
# Investment Balance Entity

A point-in-time balance of the investment account

*This model accepts additional fields of type unknown.*

## Structure

`InvestmentBalanceEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `balanceName` | `string \| undefined` | Optional | Name of the balance |
| `balanceDescription` | `string \| undefined` | Optional | Description of balance |
| `balanceType` | [`InvestmentBalanceType2 \| undefined`](../../doc/models/investment-balance-type-2.md) | Optional | AMOUNT, PERCENTAGE |
| `balanceValue` | `number \| undefined` | Optional | Value of named balance |
| `balanceDate` | `string \| undefined` | Optional | Date as of this balance |
| `currency` | [`CurrencyEntity2 \| undefined`](../../doc/models/currency-entity-2.md) | Optional | Currency if different from that of account |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "balanceDate": "2021-07-15",
  "balanceName": "balanceName0",
  "balanceDescription": "balanceDescription4",
  "balanceType": "AMOUNT",
  "balanceValue": 27.2,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

