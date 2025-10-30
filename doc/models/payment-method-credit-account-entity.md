
# Payment Method Credit Account Entity

A payment initiation party's payment method that credits an account

*This model accepts additional fields of type unknown.*

## Structure

`PaymentMethodCreditAccountEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountRegistrationId` | `string \| undefined` | Optional | Unique identifier of the registration of the destination account to the<br>payment method associated with a particular payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `directDeposit` | [`DirectDepositEntity \| undefined`](../../doc/models/direct-deposit-entity.md) | Optional | Direct deposit details |
| `destinationAccount` | [`PaymentGenericAccountEntity1 \| undefined`](../../doc/models/payment-generic-account-entity-1.md) | Optional | Destination account details |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "accountRegistrationId": "accountRegistrationId8",
  "directDeposit": {
    "directDepositId": "directDepositId8",
    "registrationTypeCode": "registrationTypeCode6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "destinationAccount": {
    "accountNumber": "accountNumber0",
    "accountType": "VARIABLEANNUITY",
    "name": "name2",
    "currencyCode": "NAD",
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

