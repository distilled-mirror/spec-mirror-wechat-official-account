# Refresh User Authorization Credentials

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: snsRefreshToken

Since the access_token has a short expiration period, you can use the refresh_token to refresh it when the access_token expires. The refresh_token is valid for 30 days. Once the refresh_token expires, the user must re-authorize.

Note: The rate limit for this API is 50,000 calls per minute.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/sns/oauth2/refresh_token?appid=APPID&grant_type=refresh_token&refresh_token=REFRESH_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API does not support third-party platform calls.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "appid",
    "Type": "string",
    "Required": "Yes",
    "Example": "-",
    "Description": "The unique identifier of the Official Account."
  },
  {
    "Parameter": "grant_type",
    "Type": "string",
    "Required": "Yes",
    "Example": "refresh_token",
    "Description": "Must be set to \"refresh_token\"."
  },
  {
    "Parameter": "refresh_token",
    "Type": "string",
    "Required": "Yes",
    "Example": "-",
    "Description": "Fill in the refresh_token parameter obtained from the access_token response."
  }
]
```

### Request Body `Request Payload`

None

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Description": "The credential for calling the Web authorization API. Note: This access_token is different from the access_token in the basic support."
  },
  {
    "Parameter": "expires_in",
    "Type": "number",
    "Description": "The expiration time of the access_token credential, in seconds."
  },
  {
    "Parameter": "refresh_token",
    "Type": "string",
    "Description": "User refresh access_token."
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Description": "The unique user identifier."
  },
  {
    "Parameter": "scope",
    "Type": "string",
    "Description": "The scopes of user authorization, separated by commas (,)."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` bash
https://api.weixin.qq.com/sns/oauth2/refresh_token?appid=APPID&grant_type=refresh_token&refresh_token=REFRESH_TOKEN
```

Response Example

``` json
{ 
  "access_token":"ACCESS_TOKEN",
  "expires_in":7200,
  "refresh_token":"REFRESH_TOKEN",
  "openid":"OPENID",
  "scope":"SCOPE" 
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40029",
    "Error Description": "Invalid code.",
    "Solution": "Invalid js_code."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Service Account": "Certified Only",
    "Mobile App": "✔",
    "Website App": "✔"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
