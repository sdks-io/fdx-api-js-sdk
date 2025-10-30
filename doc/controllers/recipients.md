# Recipients

Manage recipients

```ts
const recipientsController = new RecipientsController(client);
```

## Class Name

`RecipientsController`

## Methods

* [Create Recipient](../../doc/controllers/recipients.md#create-recipient)
* [Get Recipient](../../doc/controllers/recipients.md#get-recipient)
* [Update Recipient](../../doc/controllers/recipients.md#update-recipient)
* [Delete Recipient](../../doc/controllers/recipients.md#delete-recipient)
* [Get Registry Recipients](../../doc/controllers/recipients.md#get-registry-recipients)
* [Get Registry Recipient](../../doc/controllers/recipients.md#get-registry-recipient)


# Create Recipient

Request to Register Recipient by Creating a Recipient Record

```ts
async createRecipient(
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  body?: RecipientRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RecipientProvider>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`RecipientRequest \| undefined`](../../doc/models/recipient-request.md) | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RecipientProvider`](../../doc/models/recipient-provider.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const body: RecipientRequest = {
  clientName: 'My Example Client',
  redirectUris: [
    'https://partner.example/callback'
  ],
  description: 'Recipient Application servicing financial use case requiring permissioned data sharing',
  logoUri: 'https://client.example.org/logo.png',
  clientUri: 'https://example.net/',
  contacts: [
    'support@example.net'
  ],
  scope: 'ACCOUNT_DETAILED TRANSACTIONS INVESTMENTS',
  durationType: [
    ConsentDurationType.TimeBound
  ],
  durationPeriod: 365,
  lookbackPeriod: 365,
  registryReferences: [
    {
      registeredEntityName: 'Official recipient name',
      registeredEntityId: '4HCHXIURY78NNH6JH',
      registry: Registry.Gleif,
    }
  ],
  intermediaries: [
    {
      name: 'Data Access Platform Name',
      description: 'Data Access Platform specializing in servicing permissioned data sharing for Data Recipients',
      uri: 'https://partner.example/',
      logoUri: 'https://partner.example/logo.png',
      contacts: [
        'support@partner.com'
      ],
      registryReferences: [
        {
          registeredEntityName: 'Data Access Platform listed company Name',
          registeredEntityId: 'JJH7776512TGMEJSG',
          registry: Registry.Fdx,
        }
      ],
    },
    {
      name: 'Digital Service Provider Name',
      description: 'Digital Service Provider to the Recipient',
      uri: 'https://sub-partner-one.example/',
      logoUri: 'https://sub-partner-one.example/logo.png',
      contacts: [
        'support@sub-partner-one.com'
      ],
      registryReferences: [
        {
          registeredEntityName: 'Service Provider listed company Name',
          registeredEntityId: '9LUQNDG778LI9D1',
          registry: Registry.Gleif,
        }
      ],
    }
  ],
};

try {
  const { result, ...httpResponse } = await recipientsController.createRecipient(
    xFapiInteractionId,
    undefined,
    body
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response *(as JSON)*

```json
{
  "client_id": "V8tvEkZWhDAdxSaKGUJZ",
  "client_secret": "SpsuwZIxnp8bBEhp5sk1EKiIKTZ4X4DKU",
  "grant_types": [
    "authorization_code",
    "refresh_token"
  ],
  "token_endpoint_auth_method": "private_key_jwt",
  "registration_client_uri": "https://server.example.com/register/V8tvEkZWhDAdxSaKGUJZ",
  "status": "Approved",
  "registration_access_token": "V8tvEkZWhDAdxSaKGUJZ",
  "client_name": "My Example Client",
  "description": "Recipient Application servicing financial use case requiring permissioned data sharing",
  "redirect_uris": [
    "https://partner.example/callback"
  ],
  "logo_uri": "https://client.example.org/logo.png",
  "client_uri": "https://example.net/",
  "contacts": [
    "support@example.net"
  ],
  "scope": "ACCOUNT_DETAILED TRANSACTIONS INVESTMENTS",
  "duration_type": [
    "TIME_BOUND"
  ],
  "duration_period": 365,
  "lookback_period": 365,
  "registry_references": [
    {
      "registered_entity_name": "Official recipient name",
      "registered_entity_id": "4HCHXIURY78NNH6JH",
      "registry": "GLEIF"
    }
  ],
  "intermediaries": [
    {
      "name": "Data Access Platform Name",
      "description": "Data Access Platform specializing in servicing permissioned data sharing for Data Recipients",
      "uri": "https://partner.example/",
      "logo_uri": "https://partner.example/logo.png",
      "contacts": [
        "support@partner.com"
      ],
      "registry_references": [
        {
          "registered_entity_name": "Data Access Platform listed company Name",
          "registered_entity_id": "JJH7776512TGMEJSG",
          "registry": "FDX"
        }
      ]
    },
    {
      "name": "Digital Service Provider Name",
      "description": "Digital Service Provider to the Recipient",
      "uri": "https://sub-partner-one.example/",
      "logo_uri": "https://sub-partner-one.example/logo.png",
      "contacts": [
        "support@sub-partner-one.com"
      ],
      "registry_references": [
        {
          "registered_entity_name": "Service Provider listed company Name",
          "registered_entity_id": "9LUQNDG778LI9D1",
          "registry": "GLEIF"
        }
      ]
    }
  ]
}
```


# Get Recipient

Get a specific recipient data identified with clientId

```ts
async getRecipient(
  xFapiInteractionId: string,
  clientId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RecipientProvider>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `clientId` | `string` | Template, Required | Client Identifier. Uniquely identifies a Client<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RecipientProvider`](../../doc/models/recipient-provider.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const clientId = 'clientId6';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await recipientsController.getRecipient(
    xFapiInteractionId,
    clientId,
    fdxApiActorType
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Update Recipient

Update data for a specific recipient identified with clientId

```ts
async updateRecipient(
  xFapiInteractionId: string,
  clientId: string,
  fdxApiActorType?: FdxApiActorType,
  body?: RecipientRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RecipientProvider>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `clientId` | `string` | Template, Required | Client Identifier. Uniquely identifies a Client<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`RecipientRequest \| undefined`](../../doc/models/recipient-request.md) | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RecipientProvider`](../../doc/models/recipient-provider.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const clientId = 'clientId6';

const body: RecipientRequest = {
  clientName: 'My Example Client',
  redirectUris: [
    'https://partner.example/callback'
  ],
  description: 'Recipient Application servicing financial use case requiring permissioned data sharing',
  logoUri: 'https://client.example.org/logo.png',
  clientUri: 'https://example.net/',
  contacts: [
    'support@example.net'
  ],
  scope: 'ACCOUNT_DETAILED TRANSACTIONS INVESTMENTS',
  durationType: [
    ConsentDurationType.TimeBound
  ],
  durationPeriod: 365,
  lookbackPeriod: 365,
  registryReferences: [
    {
      registeredEntityName: 'Official recipient name',
      registeredEntityId: '4HCHXIURY78NNH6JH',
      registry: Registry.Gleif,
    }
  ],
  intermediaries: [
    {
      name: 'Data Access Platform Name',
      description: 'Data Access Platform specializing in servicing permissioned data sharing for Data Recipients',
      uri: 'https://partner.example/',
      logoUri: 'https://partner.example/logo.png',
      contacts: [
        'support@partner.com'
      ],
      registryReferences: [
        {
          registeredEntityName: 'Data Access Platform listed company Name',
          registeredEntityId: 'JJH7776512TGMEJSG',
          registry: Registry.Fdx,
        }
      ],
    },
    {
      name: 'Digital Service Provider Name',
      description: 'Digital Service Provider to the Recipient',
      uri: 'https://sub-partner-one.example/',
      logoUri: 'https://sub-partner-one.example/logo.png',
      contacts: [
        'support@sub-partner-one.com'
      ],
      registryReferences: [
        {
          registeredEntityName: 'Service Provider listed company Name',
          registeredEntityId: '9LUQNDG778LI9D1',
          registry: Registry.Gleif,
        }
      ],
    }
  ],
};

try {
  const { result, ...httpResponse } = await recipientsController.updateRecipient(
    xFapiInteractionId,
    clientId,
    undefined,
    body
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Delete Recipient

Delete data for a specific recipient identified with clientId

```ts
async deleteRecipient(
  xFapiInteractionId: string,
  clientId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `clientId` | `string` | Template, Required | Client Identifier. Uniquely identifies a Client<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const clientId = 'clientId6';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await recipientsController.deleteRecipient(
    xFapiInteractionId,
    clientId,
    fdxApiActorType
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Get Registry Recipients

Get recipients

```ts
async getRegistryRecipients(
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  offset?: string,
  limit?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RecipientRecordsAtEcosystemRegistry>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `offset` | `string \| undefined` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `limit` | `number \| undefined` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RecipientRecordsAtEcosystemRegistry`](../../doc/models/recipient-records-at-ecosystem-registry.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await recipientsController.getRegistryRecipients(
    xFapiInteractionId,
    fdxApiActorType
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response *(as JSON)*

```json
{
  "page": {
    "nextOffset": "nextoffset",
    "prevOffset": "prevoffset",
    "total": 5000
  },
  "links": {
    "next": {
      "href": "/recipients?offset=nextoffset"
    },
    "prev": {
      "href": "/recipients?offset=prevoffset"
    }
  },
  "recipients": [
    {
      "recipient_id": "12345",
      "client_name": "My Example Client",
      "redirect_uris": [
        "https://partner.example/callback"
      ],
      "description": "Recipient Application servicing financial use case requiring permissioned data sharing",
      "logo_uri": "https://client.example1.org/logo.png",
      "client_uri": "https://example1.net/",
      "contacts": [
        "support@example1.net"
      ],
      "scope": "ACCOUNT_DETAILED TRANSACTIONS INVESTMENTS",
      "duration_type": [
        "TIME_BOUND"
      ],
      "duration_period": 365,
      "lookback_period": 365,
      "registry_references": [
        {
          "registered_entity_name": "Official recipient name",
          "registered_entity_id": "4HCHXIURY78NNH6JH",
          "registry": "GLEIF"
        }
      ]
    },
    {
      "recipient_id": "23456",
      "client_name": "Another Example Client",
      "redirect_uris": [
        "https://partner.example/callback"
      ],
      "description": "Recipient Application servicing financial use case requiring permissioned data sharing",
      "logo_uri": "https://client.example2.org/logo.png",
      "client_uri": "https://example2.net/",
      "contacts": [
        "support@example2.net"
      ],
      "scope": "ACCOUNT_DETAILED INVESTMENTS",
      "duration_type": [
        "TIME_BOUND"
      ],
      "duration_period": 365,
      "lookback_period": 365,
      "registry_references": [
        {
          "registered_entity_name": "Official recipient name",
          "registered_entity_id": "8XKSJGEU2465KSOGI",
          "registry": "GLEIF"
        }
      ]
    }
  ]
}
```


# Get Registry Recipient

Get a specific recipient

```ts
async getRegistryRecipient(
  xFapiInteractionId: string,
  recipientId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RecipientRecordAtEcosystemRegistry>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `recipientId` | `string` | Template, Required | Recipient Identifier. Uniquely identifies a Recipient<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RecipientRecordAtEcosystemRegistry`](../../doc/models/recipient-record-at-ecosystem-registry.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const recipientId = 'recipientId4';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await recipientsController.getRegistryRecipient(
    xFapiInteractionId,
    recipientId,
    fdxApiActorType
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response *(as JSON)*

```json
{
  "recipient_id": "12345",
  "client_name": "My Example Client",
  "redirect_uris": [
    "https://partner.example/callback"
  ],
  "description": "Recipient Application servicing financial use case requiring permissioned data sharing",
  "logo_uri": "https://client.example.org/logo.png",
  "client_uri": "https://example.net/",
  "contacts": [
    "support@example.net"
  ],
  "scope": "ACCOUNT_DETAILED TRANSACTIONS INVESTMENTS",
  "duration_type": [
    "TIME_BOUND"
  ],
  "duration_period": 365,
  "lookback_period": 365,
  "registry_references": [
    {
      "registered_entity_name": "Official recipient name",
      "registered_entity_id": "4HCHXIURY78NNH6JH",
      "registry": "GLEIF"
    }
  ]
}
```

