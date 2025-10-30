
# Transaction

Base entity for financial transactions

*This model accepts additional fields of type unknown.*

## Structure

`Transaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountCategory` | `string \| undefined` | Optional | - |
| `accountId` | `string \| undefined` | Optional | Corresponds to AccountId in Account<br><br>**Constraints**: *Maximum Length*: `256` |
| `transactionId` | `string \| undefined` | Optional | Long term persistent identity of the transaction (unique to account)<br><br>**Constraints**: *Maximum Length*: `256` |
| `referenceTransactionId` | `string \| undefined` | Optional | For reverse postings, the identity of the transaction being reversed. For the correction transaction, the identity of the reversing post. For credit card posting transactions, the identity of the authorization transaction<br><br>**Constraints**: *Maximum Length*: `256` |
| `postedTimestamp` | `string \| undefined` | Optional | The date and time that the transaction was posted to the account. If not provided then TransactionTimestamp can be used as PostedTimeStamp |
| `transactionTimestamp` | `string \| undefined` | Optional | The date and time that the transaction was added to the server backend systems |
| `description` | `string \| undefined` | Optional | The description of the transaction, such as information about a merchant's name or place of business in a manner that is user friendly and accessible to the customer |
| `memo` | `string \| undefined` | Optional | Secondary transaction description<br><br>**Constraints**: *Maximum Length*: `255` |
| `debitCreditMemo` | [`DebitCreditMemo2 \| undefined`](../../doc/models/debit-credit-memo-2.md) | Optional | DEBIT, CREDIT, MEMO |
| `category` | `string \| undefined` | Optional | Transaction category, preferably MCC or SIC. |
| `subCategory` | `string \| undefined` | Optional | Transaction category detail specifying the standard of the transaction category. For example, "MCC" |
| `reference` | `string \| undefined` | Optional | A tracking reference identifier |
| `status` | [`TransactionStatus2 \| undefined`](../../doc/models/transaction-status-2.md) | Optional | PENDING, MEMO, POSTED, AUTHORIZATION |
| `amount` | `number \| undefined` | Optional | The amount of money in the account currency |
| `foreignAmount` | `number \| undefined` | Optional | The amount of money in the foreign currency |
| `foreignCurrency` | [`Iso4217CurrencyCode2 \| undefined`](../../doc/models/iso-4217-currency-code-2.md) | Optional | The ISO 4217 code of the foreign currency |
| `imageIds` | `string[] \| undefined` | Optional | Array of Image Identifiers (unique to this transaction) used to retrieve Images of check or transaction receipt |
| `lineItem` | [`LineItemEntity[] \| undefined`](../../doc/models/line-item-entity.md) | Optional | Breakdown of the transaction details |
| `reward` | [`TransactionRewardEntity2 \| undefined`](../../doc/models/transaction-reward-entity-2.md) | Optional | Rewards earned with this transaction |
| `fiAttributes` | [`FiAttributeEntity[] \| undefined`](../../doc/models/fi-attribute-entity.md) | Optional | Array of FI-specific attributes |
| `links` | [`HateoasLink[] \| undefined`](../../doc/models/hateoas-link.md) | Optional | Links (unique to this transaction) used to retrieve images of checks or transaction receipts |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "postedTimestamp": "07/15/2021 14:46:41",
  "transactionTimestamp": "07/15/2021 14:46:41",
  "accountCategory": "Transaction",
  "accountId": "accountId4",
  "transactionId": "transactionId4",
  "referenceTransactionId": "referenceTransactionId4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

