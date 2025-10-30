
# Tax Refund Direct Deposit 2

Tax refund direct deposit information

*This model accepts additional fields of type unknown.*

## Structure

`TaxRefundDirectDeposit2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `institutionName` | `string \| undefined` | Optional | Name of institution |
| `rtn` | `string \| undefined` | Optional | Routing transit number |
| `accountNumber` | `string \| undefined` | Optional | Account number |
| `accountNickName` | `string \| undefined` | Optional | Account nickname |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "institutionName": "institutionName0",
  "rtn": "rtn6",
  "accountNumber": "accountNumber0",
  "accountNickName": "accountNickName8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

