
# Fdx Jwt Profile

FDX JWT Profile enabling transport of ConsentGrant details in OAuth 'access_token', extended from [JSON Web Token (JWT) Profile for OAuth 2.0 Access Tokens](https://datatracker.ietf.org/doc/html/rfc9068)

*This model accepts additional fields of type unknown.*

## Structure

`FdxJwtProfile`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `iss` | `string \| undefined` | Optional | Issuer claim 'iss' identifies the principal that issued the JWT. Contains a [StringOrURI](https://datatracker.ietf.org/doc/html/rfc7519#section-2) value |
| `sub` | `string \| undefined` | Optional | Subject claim 'sub' identifies the principal that is the subject of the JWT. Contains a [StringOrURI](https://datatracker.ietf.org/doc/html/rfc7519#section-2) value |
| `aud` | `string \| undefined` | Optional | Audience claim 'aud' identifies the recipients for whom the JWT is intended. May be a single StringOrURI value or an array of [StringOrURI](https://datatracker.ietf.org/doc/html/rfc7519#section-2) values |
| `exp` | `number \| undefined` | Optional | Expiration Time claim 'exp' identifies the time on or after which the JWT MUST NOT be accepted Contains a number which is a [NumericDate](https://datatracker.ietf.org/doc/html/rfc7519#section-2) value |
| `iat` | `number \| undefined` | Optional | Issued At claim 'iat' identifies the time at which the JWT was issued. Contains a number which is a [NumericDate](https://datatracker.ietf.org/doc/html/rfc7519#section-2) value |
| `jti` | `string \| undefined` | Optional | JWT ID claim 'jti' provides a unique identifier for the JWT. Contains a case-sensitive string value |
| `clientId` | `string \| undefined` | Optional | The unique client identifier for the Data Recipient granted the consent |
| `scope` | `string \| undefined` | Optional | Space-delimited array of any number of scopes from those in FdxOauthScope, plus 'openid' and 'offline_access' |
| `fdxConsentId` | `string \| undefined` | Optional | Unique ID for a consent grant<br><br>**Constraints**: *Maximum Length*: `256` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "iss": "iss6",
  "sub": "sub2",
  "aud": "aud6",
  "exp": 63.8,
  "iat": 205.34,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

