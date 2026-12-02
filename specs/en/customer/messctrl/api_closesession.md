# Close Session

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: closeSession

This API is used to close an established customer service session.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/customservice/kfsession/close?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 1, 6, 100-101

- After the service provider obtains one of the permission set authorizations, it can use [authorizer_access_token](/doc/oplatform/developers/dev/AuthorizerAccessToken.en.md) to call on behalf of Merchant, for details please refer to [Third-party Call](/doc/oplatform/Third-party_Platforms/2.0/Before_Develop/call_interface.en.md) documentation.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "kf_account",
    "Type": "string",
    "Required": "Yes",
    "Example": "test1@test",
    "Description": "Complete customer service account, in the format: account_prefix@official_account_wechat_id."
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Required": "Yes",
    "Example": "OPENID",
    "Description": "The fan's openid."
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "errcode",
    "Type": "number",
    "Description": "Return code."
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error message."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "kf_account": "test1@test",
  "openid": "OPENID"
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  },
  {
    "Error Code": "40003",
    "Error Description": "invalid openid",
    "Solution": "Invalid OpenID. Please verify whether the user has followed the official account, or if the OpenID belongs to another official account."
  },
  {
    "Error Code": "65413",
    "Error Description": "no effective session for the customer",
    "Solution": "Session information for the corresponding user does not exist."
  },
  {
    "Error Code": "65414",
    "Error Description": "another worker is serving the customer",
    "Solution": "The customer is currently being served by another agent."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "Certified Only",
    "Service Account": "Certified Only"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
