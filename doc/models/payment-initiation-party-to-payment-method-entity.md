
# Payment Initiation Party to Payment Method Entity

Registration between a payment initiation party and a Payment Method

*This model accepts additional fields of type unknown.*

## Structure

`PaymentInitiationPartyToPaymentMethodEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `registrationId` | `string \| undefined` | Optional | Registration ID<br><br>**Constraints**: *Maximum Length*: `256` |
| `paymentMethod` | [`PaymentMethodEntity2 \| undefined`](../../doc/models/payment-method-entity-2.md) | Optional | Payment method details |
| `account` | [`PaymentInitiationPartyToPaymentMethodEntityAccount \| undefined`](../../doc/models/containers/payment-initiation-party-to-payment-method-entity-account.md) | Optional | This is a container for any-of cases. |
| `locations` | [`PaymentDeliveryAddressEntity[] \| undefined`](../../doc/models/payment-delivery-address-entity.md) | Optional | Address associated with the payment method registration of a payment initiation party |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "registrationId": "registrationId2",
  "paymentMethod": {
    "paymentMethodId": "paymentMethodId4",
    "externalLocalInstrument1Code": "externalLocalInstrument1Code0",
    "externalClearingSystemIdentification1Code": "externalClearingSystemIdentification1Code6",
    "externalClearingSystemIdentification1Proprietary": "externalClearingSystemIdentification1Proprietary0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "account": {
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
  },
  "locations": [
    {
      "type": "HOME",
      "address": {
        "emailAddressText": "emailAddressText4",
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
    {
      "type": "HOME",
      "address": {
        "emailAddressText": "emailAddressText4",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

