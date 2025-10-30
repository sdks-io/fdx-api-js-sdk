
# Employee Entity

Represents an employee

*This model accepts additional fields of type unknown.*

## Structure

`EmployeeEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `emails` | `string[] \| undefined` | Optional | Array of the contact email addresses |
| `addresses` | [`DeliveryAddress[] \| undefined`](../../doc/models/delivery-address.md) | Optional | Array of the contact physical addresses |
| `telephones` | [`TelephoneNumber[] \| undefined`](../../doc/models/telephone-number.md) | Optional | Array of the contact telephone numbers |
| `dateOfBirth` | `string \| undefined` | Optional | The person's date of birth |
| `taxId` | `string \| undefined` | Optional | Country specific Tax Id associated with this customer (SIN or NAS in Canada, SSN or TIN in US, etc.) |
| `taxIdCountry` | [`Iso3166CountryCode \| undefined`](../../doc/models/iso-3166-country-code.md) | Optional | Country originating the Customer's taxId element |
| `governmentId` | `string \| undefined` | Optional | A federal (such as passport) or state (such as driver's license) issued identifier |
| `employeeId` | `string \| undefined` | Optional | Provider's long-term persistent id for the employee<br><br>**Constraints**: *Maximum Length*: `256` |
| `name` | [`IndividualName`](../../doc/models/individual-name.md) | Required | Employee's full name |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "dateOfBirth": "2021-07-15",
  "name": {
    "first": "first6",
    "middle": "middle6",
    "last": "last0",
    "suffix": "suffix0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "emails": [
    "emails7",
    "emails8",
    "emails9"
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
  "taxId": "taxId4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

