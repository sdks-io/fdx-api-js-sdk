
# Business Customer Entity

The business customer information, only used if 'type' is 'BUSINESS'.

*This model accepts additional fields of type unknown.*

## Structure

`BusinessCustomerEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | Name of business customer |
| `registeredAgents` | [`CustomerNameEntity1[] \| undefined`](../../doc/models/customer-name-entity-1.md) | Optional | A list of registered agents who act on behalf of the business customer |
| `registeredId` | `string \| undefined` | Optional | The registered tax identification number (TIN) or other identifier of business customer |
| `industryCode` | [`IndustryCode \| undefined`](../../doc/models/industry-code.md) | Optional | Industry code and type |
| `domicile` | [`DomicileEntity \| undefined`](../../doc/models/domicile-entity.md) | Optional | The country and region of the business customer's location |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name0",
  "registeredAgents": [
    {
      "first": "first6",
      "middle": "middle6",
      "last": "last0",
      "suffix": "suffix0",
      "prefix": "prefix8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "registeredId": "registeredId6",
  "industryCode": {
    "type": "SIC",
    "code": "code0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "domicile": {
    "region": "region2",
    "country": "EC",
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

