
# Debt Security Entity

An investment in a debt security

*This model accepts additional fields of type unknown.*

## Structure

`DebtSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `parValue` | `number \| undefined` | Optional | Par value amount |
| `debtType` | [`DebtType2 \| undefined`](../../doc/models/debt-type-2.md) | Optional | Debt type. One of COUPON, ZERO |
| `debtClass` | [`DebtClass2 \| undefined`](../../doc/models/debt-class-2.md) | Optional | Classification of debt. One of TREASURY, MUNICIPAL, CORPORATE, OTHER |
| `couponRate` | `number \| undefined` | Optional | Bond coupon rate for next closest call date |
| `couponDate` | `string \| undefined` | Optional | Maturity date for next coupon |
| `couponMatureFrequency` | [`CouponMatureFrequency2 \| undefined`](../../doc/models/coupon-mature-frequency-2.md) | Optional | When coupons mature. One of MONTHLY, QUARTERLY,  SEMIANNUAL, ANNUAL, OTHER |
| `callPrice` | `number \| undefined` | Optional | Bond call price |
| `yieldToCall` | `number \| undefined` | Optional | Yield to next call |
| `callDate` | `string \| undefined` | Optional | Next call date |
| `callType` | [`CallType2 \| undefined`](../../doc/models/call-type-2.md) | Optional | Type of next call. One of CALL, PUT, PREFUND, MATURITY |
| `yieldToMaturity` | `number \| undefined` | Optional | Yield to maturity |
| `bondMaturityDate` | `string \| undefined` | Optional | Bond maturity date |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "couponDate": "2021-07-15",
  "callDate": "2021-07-15",
  "bondMaturityDate": "2021-07-15",
  "securityCategory": "Debt Security entity",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "parValue": 174.38,
  "debtType": "COUPON",
  "debtClass": "OTHER",
  "couponRate": 72.78
}
```

