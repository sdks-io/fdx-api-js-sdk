
# Payment Generic Account Entity

Payment Generic Account information

*This model accepts additional fields of type unknown.*

## Structure

`PaymentGenericAccountEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountNumber` | `string \| undefined` | Optional | Unique identifier of the account number<br><br>**Constraints**: *Maximum Length*: `256` |
| `accountType` | [`AccountType \| undefined`](../../doc/models/account-type.md) | Optional | Account type |
| `name` | `string \| undefined` | Optional | Account name |
| `currencyCode` | [`Iso4217CurrencyCode \| undefined`](../../doc/models/iso-4217-currency-code.md) | Optional | ISO 4217 currency code |
| `id` | [`PaymentGenericAccountEntityId \| undefined`](../../doc/models/containers/payment-generic-account-entity-id.md) | Optional | This is a container for any-of cases. |
| `branch` | [`BranchEntity1 \| undefined`](../../doc/models/branch-entity-1.md) | Optional | Branch details associated with this account |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "accountNumber": "accountNumber0",
  "accountType": "SPECIFIEDPENSIONPLAN",
  "name": "name2",
  "currencyCode": "PGK",
  "id": {
    "iban2007Id": "iban2007Id4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

