
# Open Order Entity

An open investment transaction order

*This model accepts additional fields of type unknown.*

## Structure

`OpenOrderEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `string \| undefined` | Optional | Long-term persistent identity of the order. Id for this order transaction<br><br>**Constraints**: *Maximum Length*: `256` |
| `securityId` | `string \| undefined` | Optional | Unique identifier of security |
| `securityIdType` | [`SecurityIdType1 \| undefined`](../../doc/models/security-id-type-1.md) | Optional | CINS, CMC, CME, CUSIP, ISIN, ITSA, NASDAQ, SEDOL, SICC, VALOR, WKN |
| `symbol` | `string \| undefined` | Optional | Market symbol |
| `description` | `string \| undefined` | Optional | Description of order |
| `units` | `number \| undefined` | Optional | Number of units (shares or bonds etc.) |
| `orderType` | [`OrderType2 \| undefined`](../../doc/models/order-type-2.md) | Optional | Type of order. One of BUY, SELL, BUYTOCOVER, BUYTOOPEN, SELLTOCOVER, SELLTOOPEN,  SELLSHORT, SELLCLOSE |
| `orderDate` | `string \| undefined` | Optional | Order date |
| `unitPrice` | `number \| undefined` | Optional | Unit price |
| `unitType` | [`UnitType3 \| undefined`](../../doc/models/unit-type-3.md) | Optional | Type of unit. One of SHARES, CURRENCY |
| `orderDuration` | [`OrderDuration2 \| undefined`](../../doc/models/order-duration-2.md) | Optional | This order is good for DAY, GOODTILLCANCEL, IMMEDIATE |
| `subAccount` | [`SubAccountType4 \| undefined`](../../doc/models/sub-account-type-4.md) | Optional | CASH, MARGIN, SHORT, OTHER |
| `limitPrice` | `number \| undefined` | Optional | Limit price |
| `stopPrice` | `number \| undefined` | Optional | Stop price |
| `inv401KSource` | [`Investment401KSourceType1 \| undefined`](../../doc/models/investment-401-k-source-type-1.md) | Optional | For 401(k) accounts, source of money for this order. PRETAX, AFTERTAX, MATCH, PROFITSHARING, ROLLOVER, OTHERVEST, OTHERNONVEST. Default if not present is OTHERNONVEST |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "orderDate": "2021-07-15",
  "orderId": "orderId6",
  "securityId": "securityId8",
  "securityIdType": "SEDOL",
  "symbol": "symbol2",
  "description": "description4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

