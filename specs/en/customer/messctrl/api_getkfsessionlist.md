# Retrieve Customer Service Session List

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getkfsessionlist

This API is used to retrieve the current session list for a specified customer service account.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/customservice/kfsession/getsessionlist?access_token=ACCESS_TOKEN&kf_account=test1@test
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
    "Example": "ACCESS_TOKEN",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  },
  {
    "Parameter": "kf_account",
    "Type": "string",
    "Required": "Yes",
    "Example": "test1@test",
    "Description": "Complete customer service account identifier"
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
    "Parameter": "sessionlist",
    "Type": "objarray",
    "Description": "Session list"
  }
]
```

">

### Res.sessionlist(Array) `Object Payload`

Session list

```json
[
  {
    "Parameter": "createtime",
    "Type": "timestamp",
    "Description": "Session access time"
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Description": "User OpenID"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
https://api.weixin.qq.com/customservice/kfsession/getsessionlist?access_token=ACCESS_TOKEN&kf_account=KFACCOUNT
```

Response Example

``` json
{
  "sessionlist": [
    {
      "createtime": 123456789,
      "openid": "OPENID"
    }
  ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "OK or in a normal state",
    "Solution": "\"OK\" indicates a transition from an abnormal to a normal state. \"In a normal state\" indicates that the state was normal from the beginning."
  },
  {
    "Error Code": "65401",
    "Error Description": "invalid custom service account",
    "Solution": "Invalid customer service account"
  },
  {
    "Error Code": "65402",
    "Error Description": "the custom service account need to bind a wechat user",
    "Solution": "The customer service account is not yet bound to a WeChat ID and cannot be put into use."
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
