
# Holding Entity

A holding in an investment account

*This model accepts additional fields of type unknown.*

## Structure

`HoldingEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `holdingId` | `string \| undefined` | Optional | Long term persistent identity of the holding<br><br>**Constraints**: *Maximum Length*: `256` |
| `securityIds` | [`SecurityIdEntity[] \| undefined`](../../doc/models/security-id-entity.md) | Optional | Unique identifiers for the security |
| `holdingName` | `string \| undefined` | Optional | Holding name or security name |
| `holdingType` | [`HoldingType2 \| undefined`](../../doc/models/holding-type-2.md) | Optional | ANNUITY, BOND, CD, DIGITALASSET, MUTUALFUND, OPTION, OTHER, STOCK |
| `holdingSubType` | [`HoldingSubType2 \| undefined`](../../doc/models/holding-sub-type-2.md) | Optional | MONEYMARKET, CASH |
| `positionType` | [`PositionType1 \| undefined`](../../doc/models/position-type-1.md) | Optional | LONG, SHORT |
| `heldInAccount` | [`HeldInAccount2 \| undefined`](../../doc/models/held-in-account-2.md) | Optional | Sub-account CASH, MARGIN, SHORT, OTHER |
| `description` | `string \| undefined` | Optional | The description of the holding |
| `symbol` | `string \| undefined` | Optional | Ticker / Market symbol |
| `originalPurchaseDate` | `string \| undefined` | Optional | Date of original purchase |
| `purchasedPrice` | `number \| undefined` | Optional | Price of holding at the time of purchase |
| `currentAmortizationFactor` | `number \| undefined` | Optional | Ranges from 0.0 - 1.0 indicates the adjustment to the calculation of the market value. 'currentUnitPrice * quantity * currentAmortizationFactor =  marketValue'<br><br>**Default**: `1`<br><br>**Constraints**: `>= 0`, `<= 1` |
| `currentUnitPrice` | `number \| undefined` | Optional | Current unit price |
| `changeInPrice` | `number \| undefined` | Optional | Change in current price compared to previous day's close |
| `currentUnitPriceDate` | `string \| undefined` | Optional | Current unit price as of date |
| `units` | `number \| undefined` | Optional | Required for stock, mutual funds. Number of shares (with decimals) |
| `marketValue` | `number \| undefined` | Optional | Market value at the time of data retrieved |
| `faceValue` | `number \| undefined` | Optional | Required for bonds. Face value at the time of data retrieved |
| `averageCost` | `boolean \| undefined` | Optional | Cost is average of all purchases for holding |
| `cashAccount` | `boolean \| undefined` | Optional | If true, indicates that this holding is used to maintain proceeds from sales, dividends, and other cash postings to the investment account |
| `rate` | `number \| undefined` | Optional | For CDs, bonds, and other rate based holdings |
| `expirationDate` | `string \| undefined` | Optional | For CDs, bonds, and other time-based holdings |
| `inv401KSource` | [`Investment401KSourceType4 \| undefined`](../../doc/models/investment-401-k-source-type-4.md) | Optional | Source for money for this security. One of PRETAX, AFTERTAX, MATCH, PROFITSHARING, ROLLOVER, OTHERVEST, OTHERNONVEST |
| `currency` | [`CurrencyEntity1 \| undefined`](../../doc/models/currency-entity-1.md) | Optional | Currency information if it is different from Account entity |
| `assetClasses` | [`PortionEntity[] \| undefined`](../../doc/models/portion-entity.md) | Optional | Percent breakdown by asset class |
| `fiAssetClasses` | [`FiPortionEntity[] \| undefined`](../../doc/models/fi-portion-entity.md) | Optional | Percent breakdown by FI-specific asset class percentage breakdown |
| `fiAttributes` | [`FiAttributeEntity[] \| undefined`](../../doc/models/fi-attribute-entity.md) | Optional | Array of FI-specific attributes |
| `taxLots` | [`TaxLotEntity[] \| undefined`](../../doc/models/tax-lot-entity.md) | Optional | Breakdown by tax lot |
| `digitalUnits` | `string \| undefined` | Optional | Specify units to full precision with unlimited digits after decimal point |
| `security` | [`HoldingEntitySecurity \| undefined`](../../doc/models/containers/holding-entity-security.md) | Optional | This is a container for any-of cases. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "originalPurchaseDate": "2021-07-15",
  "currentAmortizationFactor": 1,
  "currentUnitPriceDate": "2021-07-15",
  "expirationDate": "2021-07-15",
  "holdingId": "holdingId0",
  "securityIds": [
    {
      "id": "id6",
      "idType": "CINS",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "holdingName": "holdingName6",
  "holdingType": "ANNUITY",
  "holdingSubType": "CASH",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

