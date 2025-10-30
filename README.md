
# Getting Started with FDX API

## Introduction

Financial Data Exchange V6.2.0 Consent API

## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install fdx-api-sdk-ts@1.0.0
```

For additional package details, see the [Npm page for the fdx-api-sdk-ts@1.0.0 npm](https://www.npmjs.com/package/fdx-api-sdk-ts/v/1.0.0).

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | `Environment` | The API environment. <br> **Default: `Environment.Production`** |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| logging | [`PartialLoggingOptions`](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/partial-logging-options.md) | Logging Configuration to enable logging |
| bearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md) | The credential object for bearerAuth |
| taxBasicAuthCredentials | [`TaxBasicAuthCredentials`](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/auth/basic-authentication.md) | The credential object for taxBasicAuth |

The API client can be initialized as follows:

```ts
import { Client, Environment, LogLevel } from 'fdx-api-sdk-ts';

const client = new Client({
  bearerAuthCredentials: {
    accessToken: 'AccessToken'
  },
  taxBasicAuthCredentials: {
    username: 'Username',
    password: 'Password'
  },
  timeout: 0,
  environment: Environment.Production,
  logging: {
    logLevel: LogLevel.Info,
    logRequest: {
      logBody: true
    },
    logResponse: {
      logHeaders: true
    }
  },
});
```

## Authorization

This API uses the following authentication schemes.

* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md)
* [`TaxBasicAuth (Basic Authentication)`](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/auth/basic-authentication.md)

## List of APIs

* [User Consent](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/user-consent.md)
* [Account Information](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/account-information.md)
* [Account Statements](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/account-statements.md)
* [Account Transactions](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/account-transactions.md)
* [Money Movement](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/money-movement.md)
* [Personal Information](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/personal-information.md)
* [Reward Program Categories](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/reward-program-categories.md)
* [Reward Program Information](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/reward-program-information.md)
* [Event Notifications](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/event-notifications.md)
* [Fraud Notification](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/fraud-notification.md)
* [Internal Transfers](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/internal-transfers.md)
* [Payee Management](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/payee-management.md)
* [Payment Initiation Parties](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/payment-initiation-parties.md)
* [Recurring Payments](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/recurring-payments.md)
* [Payroll Information](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/payroll-information.md)
* [Submit Tax Forms](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/submit-tax-forms.md)
* [Tax Forms](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/tax-forms.md)
* [Resource Information](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/resource-information.md)
* [Meta](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/meta.md)
* [Payments](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/payments.md)
* [Recipients](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/controllers/recipients.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/proxy-settings.md)
* [PartialLoggingOptions](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/partial-logging-options.md)
* [PartialRequestLoggingOptions](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/partial-request-logging-options.md)
* [PartialResponseLoggingOptions](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/partial-response-logging-options.md)
* [LoggerInterface](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/logger-interface.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/api-response.md)
* [ApiError](https://www.github.com/sdks-io/fdx-api-js-sdk/tree/1.0.0/doc/api-error.md)

