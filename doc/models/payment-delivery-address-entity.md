
# Payment Delivery Address Entity

A single location for a party. A party (e.g. Branch) can have multiple registered
locations; street addresses, email addresses and/or telephone numbers

*This model accepts additional fields of type unknown.*

## Structure

`PaymentDeliveryAddressEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`DeliveryAddressType \| undefined`](../../doc/models/delivery-address-type.md) | Optional | Type of delivery address |
| `address` | [`PaymentDeliveryAddressEntityAddress \| undefined`](../../doc/models/containers/payment-delivery-address-entity-address.md) | Optional | This is a container for any-of cases. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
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
```

