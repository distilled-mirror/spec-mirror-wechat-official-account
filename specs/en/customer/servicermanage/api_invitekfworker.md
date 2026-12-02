# Invite WeChat Account to Bind Customer Service Account

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: invitekfworker

This API is used to invite a WeChat ID to bind a customer service account.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/customservice/kfaccount/inviteworker?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 1, 6, 19, 100-101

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
    "Description": "Full customer service account. Format: Account prefix@Official Account WeChat ID."
  },
  {
    "Parameter": "invite_wx",
    "Type": "string",
    "Required": "Yes",
    "Description": "WeChat ID of the customer service representative receiving the binding invitation."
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
    "Description": "Error code."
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
    "kf_account" : "test1@test",
    "invite_wx" : "test_kfwx"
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
    "Error Code": "65407",
    "Error Description": "the wechat user have been one of your workers",
    "Solution": "Already a customer service agent for the Official Account."
  },
  {
    "Error Code": "65408",
    "Error Description": "you have already invited the wechat user",
    "Solution": "Invitation already sent."
  },
  {
    "Error Code": "65409",
    "Error Description": "wechat account invalid",
    "Solution": "Invalid WeChat ID."
  },
  {
    "Error Code": "65410",
    "Error Description": "too many custom service accounts bound by the worker",
    "Solution": "Binding limit exceeded."
  },
  {
    "Error Code": "65411",
    "Error Description": "a effective invitation to bind the custom service account exists",
    "Solution": "Pending invitation exists."
  },
  {
    "Error Code": "65412",
    "Error Description": "the custom service account have been bound by a wechat user",
    "Solution": "WeChat ID already bound.\n>>"
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "✔",
    "Official Account": "Certified Only",
    "Service Account": "Certified Only",
    "Mini Game": "✔"
  }
]
```

- ✔：This account type can call this API。
- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
