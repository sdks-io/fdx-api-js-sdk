
# Iso 93622022 Business Identifier Code Entity

[ISO 9362:2022](https://www.swift.com/standards/data-standards/bic-business-identifier-code)
Business Identifier Code for Financial Institutions
(see [whitepaper](https://www.swift.com/swift-resource/14256/download)), supercedes ISO 9362:2014

*This model accepts additional fields of type unknown.*

## Structure

`Iso93622022BusinessIdentifierCodeEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `businessIdCode2022` | `string \| undefined` | Optional | ISO 9362:2022 business identifier code of the financial institution<br><br>**Constraints**: *Maximum Length*: `11` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "businessIdCode2022": "businessIdCode20228",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

