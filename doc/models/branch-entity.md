
# Branch Entity

Details on the Branch that is owning the destination account

*This model accepts additional fields of type unknown.*

## Structure

`BranchEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `branchId` | `string \| undefined` | Optional | Branch number |
| `name` | `string \| undefined` | Optional | Name of the branch |
| `locations` | [`PaymentDeliveryAddressEntity[] \| undefined`](../../doc/models/payment-delivery-address-entity.md) | Optional | Location of the branch |
| `financialInstitution` | [`FinancialInstitutionEntity2 \| undefined`](../../doc/models/financial-institution-entity-2.md) | Optional | Financial institution associated with the branch |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "branchId": "branchId2",
  "name": "name0",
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
  "financialInstitution": {
    "name": "name0",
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

