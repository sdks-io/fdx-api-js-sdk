
# Financial Institution Entity 2

Financial institution associated with the branch

*This model accepts additional fields of type unknown.*

## Structure

`FinancialInstitutionEntity2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | Name of the financial institution |
| `fiId` | [`FinancialInstitutionEntity2FiId \| undefined`](../../doc/models/containers/financial-institution-entity-2-fi-id.md) | Optional | This is a container for any-of cases. |
| `locations` | [`PaymentDeliveryAddressEntity[] \| undefined`](../../doc/models/payment-delivery-address-entity.md) | Optional | Location of the financial institution |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name6",
  "fiId": {
    "bicFIDec2014Id": "bicFIDec2014Id2",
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

