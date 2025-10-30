
# Registry Reference

Used for registry references. Properties in this structure use 'snake_case' names to match the properties in [IETF RFC 7591](https://datatracker.ietf.org/doc/rfc7591/)

*This model accepts additional fields of type unknown.*

## Structure

`RegistryReference`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `registeredEntityName` | `string \| undefined` | Optional | The legal company name for the intermediary |
| `registeredEntityId` | `string \| undefined` | Optional | An ID representing the intermediary that can be looked up from a legal identity registry source |
| `registry` | [`Registry \| undefined`](../../doc/models/registry.md) | Optional | The Registry source |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "registered_entity_name": "registered_entity_name0",
  "registered_entity_id": "registered_entity_id0",
  "registry": "ICANN",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

