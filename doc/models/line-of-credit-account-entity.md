
# Line of Credit Account Entity

A line of credit account

*This model accepts additional fields of type unknown.*

## Structure

`LineOfCreditAccountEntity`

## Inherits From

[`AccountEntity`](../../doc/models/account-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `balanceAsOf` | `string \| undefined` | Optional | As-of date for balances |
| `creditLine` | `number \| undefined` | Optional | Credit limit |
| `availableCredit` | `number \| undefined` | Optional | Available credit |
| `nextPaymentAmount` | `number \| undefined` | Optional | Amount of next payment |
| `nextPaymentDate` | `string \| undefined` | Optional | Due date of next payment |
| `principalBalance` | `number \| undefined` | Optional | Principal balance |
| `currentBalance` | `number \| undefined` | Optional | Current balance of the line of credit |
| `minimumPaymentAmount` | `number \| undefined` | Optional | Minimum payment amount, which is due at the date specified in `nextPaymentDate` |
| `lastPaymentAmount` | `number \| undefined` | Optional | Last payment amount |
| `lastPaymentDate` | `string \| undefined` | Optional | Last payment date |
| `pastDueAmount` | `number \| undefined` | Optional | Past Due Amount |
| `lastStmtBalance` | `number \| undefined` | Optional | Last Statement Balance |
| `lastStmtDate` | `string \| undefined` | Optional | Last Statement Date |
| `purchasesApr` | `number \| undefined` | Optional | Purchases APR |
| `advancesApr` | `number \| undefined` | Optional | Advances APR |
| `cashAdvanceLimit` | `number \| undefined` | Optional | Cash advance limit |
| `availableCash` | `number \| undefined` | Optional | Available cash |
| `financeCharges` | `number \| undefined` | Optional | Finance charges |
| `cardNetwork` | `string \| undefined` | Optional | Card network, e.g. "VISA", "MASTERCARD", "AMERICAN_EXPRESS", "DISCOVER", "INTERLINK", "STAR" etc. |
| `cardArt` | [`CardArtEntity2 \| undefined`](../../doc/models/card-art-entity-2.md) | Optional | Any Art associated to the Card related to the account |
| `transactions` | [`LineOfCreditTransactionEntity[] \| undefined`](../../doc/models/line-of-credit-transaction-entity.md) | Optional | Transactions on the line-of-credit account |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "accountOpenDate": "2021-07-15",
  "accountCloseDate": "2021-07-15",
  "interestRateAsOf": "07/15/2021 14:46:41",
  "lastActivityDate": "2021-07-15",
  "balanceAsOf": "07/15/2021 14:46:41",
  "nextPaymentDate": "2021-07-15",
  "lastPaymentDate": "2021-07-15",
  "lastStmtDate": "2021-07-15",
  "accountCategory": "Line of Credit Account entity",
  "accountId": "accountId6",
  "error": {
    "code": "code2",
    "message": "message4",
    "debugMessage": "debugMessage4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "accountType": "SPECIFIEDPENSIONPLAN",
  "accountNumber": "accountNumber6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "parentAccountId": "parentAccountId8",
  "lineOfBusiness": "lineOfBusiness8",
  "routingTransitNumber": "routingTransitNumber0",
  "balanceType": "ASSET",
  "contact": {
    "emails": [
      "emails1",
      "emails2",
      "emails3"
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
  },
  "creditLine": 104.6,
  "availableCredit": 98.64,
  "nextPaymentAmount": 125.82
}
```

