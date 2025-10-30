
# Organization Name Entity

Logical grouping of name attributes that are particular to
an Organization type of payment initiation party

*This model accepts additional fields of type unknown.*

## Structure

`OrganizationNameEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `companyName` | `string \| undefined` | Optional | Name value of the organization |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "companyName": "companyName0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

