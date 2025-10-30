
# Account Contact Entity

Contact information for the account

*This model accepts additional fields of type unknown.*

## Structure

`AccountContactEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `emails` | `string[] \| undefined` | Optional | Array of the contact email addresses |
| `addresses` | [`DeliveryAddress[] \| undefined`](../../doc/models/delivery-address.md) | Optional | Array of the contact physical addresses |
| `telephones` | [`TelephoneNumber[] \| undefined`](../../doc/models/telephone-number.md) | Optional | Array of the contact telephone numbers |
| `holders` | [`AccountHolderEntity[] \| undefined`](../../doc/models/account-holder-entity.md) | Optional | Owners of the account |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "emails": [
    "emails1"
  ],
  "addresses": [
    {
      "line1": "line16",
      "line2": "line28",
      "line3": "line36",
      "city": "city4",
      "region": "region0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "telephones": [
    {
      "type": "FAX",
      "country": "country0",
      "number": "number4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "type": "FAX",
      "country": "country0",
      "number": "number4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "type": "FAX",
      "country": "country0",
      "number": "number4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "holders": [
    {
      "emails": [
        "emails5",
        "emails6"
      ],
      "addresses": [
        {
          "line1": "line16",
          "line2": "line28",
          "line3": "line36",
          "city": "city4",
          "region": "region0",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "line1": "line16",
          "line2": "line28",
          "line3": "line36",
          "city": "city4",
          "region": "region0",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "telephones": [
        {
          "type": "FAX",
          "country": "country0",
          "number": "number4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "dateOfBirth": "2016-03-13T12:52:32.123Z",
      "taxId": "taxId2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "emails": [
        "emails5",
        "emails6"
      ],
      "addresses": [
        {
          "line1": "line16",
          "line2": "line28",
          "line3": "line36",
          "city": "city4",
          "region": "region0",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "line1": "line16",
          "line2": "line28",
          "line3": "line36",
          "city": "city4",
          "region": "region0",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "telephones": [
        {
          "type": "FAX",
          "country": "country0",
          "number": "number4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "dateOfBirth": "2016-03-13T12:52:32.123Z",
      "taxId": "taxId2",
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

