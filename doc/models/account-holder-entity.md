
# Account Holder Entity

Extends `Customer` and adds a `relationship` field to define the customer's relationship with an account

*This model accepts additional fields of type unknown.*

## Structure

`AccountHolderEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `emails` | `string[] \| undefined` | Optional | Array of the contact email addresses |
| `addresses` | [`DeliveryAddress[] \| undefined`](../../doc/models/delivery-address.md) | Optional | Array of the contact physical addresses |
| `telephones` | [`TelephoneNumber[] \| undefined`](../../doc/models/telephone-number.md) | Optional | Array of the contact telephone numbers |
| `dateOfBirth` | `string \| undefined` | Optional | The person's date of birth |
| `taxId` | `string \| undefined` | Optional | Country specific Tax Id associated with this customer (SIN or NAS in Canada, SSN or TIN in US, etc.) |
| `taxIdCountry` | [`Iso3166CountryCode1 \| undefined`](../../doc/models/iso-3166-country-code-1.md) | Optional | Country originating the Customer's taxId element |
| `governmentId` | `string \| undefined` | Optional | A federal (such as passport) or state (such as driver's license) issued identifier |
| `customerId` | `string \| undefined` | Optional | Long-term persistent identity of the customer. This identity must be unique to the owning institution<br><br>**Constraints**: *Maximum Length*: `256` |
| `type` | [`BusinessOrConsumerType \| undefined`](../../doc/models/business-or-consumer-type.md) | Optional | Type of entity. One of BUSINESS or CONSUMER |
| `name` | [`CustomerNameEntity \| undefined`](../../doc/models/customer-name-entity.md) | Optional | The customer's name |
| `businessCustomer` | [`BusinessCustomerEntity \| undefined`](../../doc/models/business-customer-entity.md) | Optional | The business customer information, only used if 'type' is 'BUSINESS'. |
| `customerStartDate` | `string \| undefined` | Optional | The customer's start date at the financial institution |
| `lastActivityDate` | `string \| undefined` | Optional | The customer's date of last account activity at the financial institution |
| `accounts` | [`CustomerToAccountRelationshipEntity[] \| undefined`](../../doc/models/customer-to-account-relationship-entity.md) | Optional | List of accounts related to this customer |
| `relationship` | [`AccountHolderRelationship1 \| undefined`](../../doc/models/account-holder-relationship-1.md) | Optional | Customer's relationship to the account |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "dateOfBirth": "2021-07-15",
  "customerStartDate": "2021-07-15",
  "lastActivityDate": "2021-07-15",
  "emails": [
    "emails9",
    "emails0"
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
  "taxId": "taxId6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

