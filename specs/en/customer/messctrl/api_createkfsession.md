# Create Conversation

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: createkfsession

This API is used to create a conversation between a customer service representative and a user.

Note: The specified customer service account must have a bound WeChat ID and must be online.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/customservice/kfsession/create?access_token=ACCESS_TOKEN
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
    "Description": "The full customer service account, in the format: Account Prefix@Official Account WeChat ID."
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Required": "Yes",
    "Example": "OPENID",
    "Description": "The openid of the follower."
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
    "Description": "Return code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error message"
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
    "Error Code": "65400",
    "Error Description": "please enable new custom service or wait for a while if you have enabled",
    "Solution": "The new customer service feature has not been enabled or upgraded."
  },
  {
    "Error Code": "65401",
    "Error Description": "invalid custom service account",
    "Solution": "Invalid customer service account."
  },
  {
    "Error Code": "65402",
    "Error Description": "the custom service account need to bind a wechat user",
    "Solution": "The WeChat ID has not been bound and cannot be used."
  },
  {
    "Error Code": "65415",
    "Error Description": "the worker is not online",
    "Solution": "The specified customer service representative is not online."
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
