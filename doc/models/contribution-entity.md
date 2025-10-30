
# Contribution Entity

Contribution information to an investment account

*This model accepts additional fields of type unknown.*

## Structure

`ContributionEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `securityId` | `string \| undefined` | Optional | Unique identifier of security |
| `securityIdType` | [`SecurityIdType1 \| undefined`](../../doc/models/security-id-type-1.md) | Optional | CINS, CMC, CME, CUSIP, ISIN, ITSA, NASDAQ, SEDOL, SICC, VALOR, WKN |
| `employerMatchPercentage` | `number \| undefined` | Optional | Employer contribution match percentage |
| `employerMatchAmount` | `number \| undefined` | Optional | Employer contribution match amount |
| `employeePreTaxAmount` | `number \| undefined` | Optional | Employee pre-tax contribution amount |
| `employeePreTaxPercentage` | `number \| undefined` | Optional | Employee pre-tax contribution percentage |
| `employeeAfterTaxAmount` | `number \| undefined` | Optional | Employee after tax contribution amount |
| `employeeAfterTaxPercentage` | `number \| undefined` | Optional | Employee after tax contribution percentage |
| `employeeDeferPreTaxAmount` | `number \| undefined` | Optional | Employee defer pre-tax contribution match amount |
| `employeeDeferPreTaxPercentage` | `number \| undefined` | Optional | Employee defer pre-tax contribution match percentage |
| `employeeYearToDate` | `number \| undefined` | Optional | Employee total year to date contribution |
| `employerYearToDate` | `number \| undefined` | Optional | Employer total year to date contribution |
| `rolloverContributionPercentage` | `number \| undefined` | Optional | Rollover contribution percentage |
| `rolloverContributionAmount` | `number \| undefined` | Optional | Rollover contribution Amount |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "securityId": "securityId8",
  "securityIdType": "SEDOL",
  "employerMatchPercentage": 180.34,
  "employerMatchAmount": 0.1,
  "employeePreTaxAmount": 11.38,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

