
# Investment Transaction Entity

Specific transaction information

*This model accepts additional fields of type unknown.*

## Structure

`InvestmentTransactionEntity`

## Inherits From

[`Transaction`](../../doc/models/transaction.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactionType` | [`InvestmentTransactionType2 \| undefined`](../../doc/models/investment-transaction-type-2.md) | Optional | PURCHASED, SOLD, PURCHASEDTOCOVER, ADJUSTMENT, PURCHASETOOPEN, PURCHASETOCLOSE, SOLDTOOPEN, SOLDTOCLOSE, INTEREST, MARGININTEREST, REINVESTOFINCOME, RETURNOFCAPITAL, TRANSFER, CONTRIBUTION, FEE, OPTIONEXERCISE, OPTIONEXPIRATION, DIVIDEND, DIVIDENDREINVEST, SPLIT, CLOSURE, INCOME, EXPENSE, CLOSUREOPT, INVEXPENSE, JRNLSEC, JRNLFUND, OTHER, DIV, SRVCHG, DEP, DEPOSIT, ATM, POS, XFER, CHECK, PAYMENT, CASH, DIRECTDEP, DIRECTDEBIT, REPEATPMT |
| `shares` | `number \| undefined` | Optional | Required for stock, mutual funds. Number of shares (with decimals). Negative numbers indicate securities are being removed from the account |
| `faceValue` | `number \| undefined` | Optional | Cash value for bonds |
| `price` | `number \| undefined` | Optional | Unit purchase price |
| `securityId` | `string \| undefined` | Optional | Unique identifier of security |
| `securityIdType` | [`SecurityIdType1 \| undefined`](../../doc/models/security-id-type-1.md) | Optional | CINS, CMC, CME, CUSIP, ISIN, ITSA, NASDAQ, SEDOL, SICC, VALOR, WKN |
| `securityType` | [`SecurityType2 \| undefined`](../../doc/models/security-type-2.md) | Optional | BOND, DEBT, DIGITALASSET, MUTUALFUND, OPTION, OTHER, STOCK, SWEEP |
| `symbol` | `string \| undefined` | Optional | Ticker symbol |
| `markup` | `number \| undefined` | Optional | Portion of unit price that is attributed to the dealer markup |
| `commission` | `number \| undefined` | Optional | Transaction commission |
| `taxes` | `number \| undefined` | Optional | Taxes on the trade |
| `fees` | `number \| undefined` | Optional | Fees applied to the trade |
| `load` | `number \| undefined` | Optional | Load on the transaction |
| `inv401KSource` | [`Investment401KSourceType2 \| undefined`](../../doc/models/investment-401-k-source-type-2.md) | Optional | Source of money. One of PRETAX, AFTERTAX, MATCH, PROFITSHARING, ROLLOVER, OTHERVEST, OTHERNONVEST |
| `confirmationNumber` | `string \| undefined` | Optional | Confirmation number of the transaction |
| `fractionalCash` | `number \| undefined` | Optional | Cash for fractional units (used for stock splits) |
| `incomeType` | [`IncomeType2 \| undefined`](../../doc/models/income-type-2.md) | Optional | Type of investment income. One of CGLONG (capital gains-long term), CGSHORT (capital gains-short term), MISC |
| `oldUnits` | `number \| undefined` | Optional | Number of shares before split |
| `splitRatioNumerator` | `number \| undefined` | Optional | Split ratio numerator |
| `splitRatioDenominator` | `number \| undefined` | Optional | Split ratio denominator |
| `newUnits` | `number \| undefined` | Optional | Number of shares after split |
| `subAccountSec` | [`SubAccountType1 \| undefined`](../../doc/models/sub-account-type-1.md) | Optional | Sub-account security Type. One of CASH, MARGIN, SHORT, OTHERS |
| `subAccountFund` | [`SubAccountType2 \| undefined`](../../doc/models/sub-account-type-2.md) | Optional | From which account money came in. One of CASH, MARGIN, SHORT, OTHERS |
| `loanId` | `string \| undefined` | Optional | For 401k accounts only. This indicates the transaction was due to a loan or a loan repayment |
| `loanPrincipal` | `number \| undefined` | Optional | How much loan pre-payment is principal |
| `loanInterest` | `number \| undefined` | Optional | How much loan pre-payment is interest |
| `payrollDate` | `string \| undefined` | Optional | The date for the 401k transaction was obtained in payroll |
| `priorYearContrib` | `boolean \| undefined` | Optional | Indicates this buy was made using prior year's contribution |
| `withholding` | `number \| undefined` | Optional | Federal tax withholding |
| `taxExempt` | `boolean \| undefined` | Optional | Tax-exempt transaction |
| `gain` | `number \| undefined` | Optional | For sales |
| `stateWithholding` | `number \| undefined` | Optional | State tax withholding |
| `penalty` | `number \| undefined` | Optional | Indicates amount withheld due to a penalty |
| `runningBalance` | `number \| undefined` | Optional | Running balance of the position |
| `unitPrice` | `number \| undefined` | Optional | Price per commonly-quoted unit. Does not include markup/markdown, unitprice. Share price for stocks, mutual funds, and others. Percentage of par for bonds. Per share (not contract) for options |
| `units` | `number \| undefined` | Optional | For security-based actions other than stock splits, quantity. Shares for stocks, mutual funds, and others. Face value for bonds. Contracts for options |
| `unitType` | [`UnitType1 \| undefined`](../../doc/models/unit-type-1.md) | Optional | SHARES, CURRENCY |
| `transactionReason` | [`TransactionReason2 \| undefined`](../../doc/models/transaction-reason-2.md) | Optional | Reason for this transaction; CALL (the debt was called), SELL (the debt was sold), MATURITY (the debt reached maturity) |
| `accruedInterest` | `number \| undefined` | Optional | Accrued interest |
| `transferAction` | [`InvestmentTransferActionDirection2 \| undefined`](../../doc/models/investment-transfer-action-direction-2.md) | Optional | Transfer direction |
| `positionType` | [`PositionType1 \| undefined`](../../doc/models/position-type-1.md) | Optional | LONG, SHORT |
| `digitalUnits` | `string \| undefined` | Optional | Full precision unit number, unlimited digits after decimal point |
| `settlementTimestamp` | `string \| undefined` | Optional | When the trade settled |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "postedTimestamp": "07/15/2021 14:46:41",
  "transactionTimestamp": "07/15/2021 14:46:41",
  "payrollDate": "2021-07-15",
  "settlementTimestamp": "07/15/2021 14:46:41",
  "accountCategory": "Investment Transaction entity",
  "accountId": "accountId4",
  "transactionId": "transactionId4",
  "referenceTransactionId": "referenceTransactionId4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "transactionType": "ADJUSTMENT",
  "shares": 55.78,
  "faceValue": 10.94,
  "price": 166.68,
  "securityId": "securityId0"
}
```

