
# Investment Loan Entity

Any loan information against an investment account

*This model accepts additional fields of type unknown.*

## Structure

`InvestmentLoanEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `loanId` | `string \| undefined` | Optional | Unique identifier for this loan |
| `loanDescription` | `string \| undefined` | Optional | Description of loan |
| `initialLoanBalance` | `number \| undefined` | Optional | Initial loan balance amount |
| `loanStartDate` | `string \| undefined` | Optional | Start date of the loan |
| `currentLoanBalance` | `number \| undefined` | Optional | Current loan principal balance amount |
| `dateAsOf` | `string \| undefined` | Optional | Date and time of current loan balance |
| `loanRate` | `number \| undefined` | Optional | Loan annual interest rate for the loan |
| `loanPaymentAmount` | `number \| undefined` | Optional | Loan payment amount |
| `loanPaymentFrequency` | [`LoanPaymentFrequency2 \| undefined`](../../doc/models/loan-payment-frequency-2.md) | Optional | WEEKLY, BIWEEKLY, TWICEMONTHLY, MONTHLY, FOURWEEKS, BIMONTHLY, QUARTERLY, SEMIANNUALLY, ANNUALLY, OTHER |
| `loanPaymentInitial` | `number \| undefined` | Optional | Initial number of loan payments |
| `loanPaymentsRemaining` | `number \| undefined` | Optional | Remaining number of loan payments |
| `loanMaturityDate` | `string \| undefined` | Optional | Expected loan end date |
| `loanInterestToDate` | `number \| undefined` | Optional | Total interest paid to date on this loan |
| `loanTotalProjectedInterest` | `number \| undefined` | Optional | Total projected interest to be paid on this loan |
| `loanNextPaymentDate` | `string \| undefined` | Optional | The next payment date for the loan |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "loanStartDate": "2021-07-15",
  "dateAsOf": "07/15/2021 14:46:41",
  "loanMaturityDate": "2021-07-15",
  "loanNextPaymentDate": "2021-07-15",
  "loanId": "loanId6",
  "loanDescription": "loanDescription0",
  "initialLoanBalance": 46.64,
  "currentLoanBalance": 48.38,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

