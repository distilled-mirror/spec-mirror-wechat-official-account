# Retrieve the Official Account Blocklist

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getBlacklist

This API is used to retrieve the blocklist for an account. The blocklist consists of a series of OpenIDs (encrypted WeChat IDs, where each user's OpenID is unique per Official Account).

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/tags/members/getblacklist?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.user.getBlacklist

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 2, 100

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
    "Parameter": "begin_openid",
    "Type": "string",
    "Required": "No",
    "Example": "OPENID",
    "Description": "Starting OpenID. If empty, retrieval starts from the beginning."
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "total",
    "Type": "number",
    "Description": "Total number of users."
  },
  {
    "Parameter": "count",
    "Type": "number",
    "Description": "Number of users returned in this response."
  },
  {
    "Parameter": "data",
    "Type": "object",
    "Description": "User data."
  },
  {
    "Parameter": "next_openid",
    "Type": "string",
    "Description": "The OpenID immediately following the last item in this list."
  }
]
```

### Res.data `Object Payload`

User data.

```json
[
  {
    "Parameter": "openid",
    "Type": "array",
    "Description": "List of OpenIDs."
  }
]
```

## 4. Notes

1. A maximum of 1,000 OpenIDs can be retrieved per request.
2. Multiple requests may be made to retrieve the full list.
3. If `begin_openid` is empty, retrieval starts from the beginning.

## 5. Code Example

### 5.1 Get Blocklist

Request Example

``` json
{
  "begin_openid": "OPENID1"
}
```

Response Example

``` json
{
  "total": 23000,
  "count": 1000,
  "data": {
    "openid": [
      "OPENID1",
      "OPENID2"
    ]
  },
  "next_openid": "OPENID1000"
}
```

### 5.2 Error Example

Request Example

``` json
{
  "begin_openid": ""
}
```

Response Example

``` json
{
  "errcode": 40013,
  "errmsg": "invalid appid"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "The system is busy. Please try again later."
  },
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret used to obtain the \u0000INLINECODE_5\u0000 is incorrect, or the \u0000INLINECODE_6\u0000 is invalid. Please verify the AppSecret or ensure you are calling the API for the correct Official Account."
  },
  {
    "Error Code": "40003",
    "Error Description": "An invalid OpenID was provided.",
    "Solution": "Check the OpenID."
  },
  {
    "Error Code": "49003",
    "Error Description": "The provided OpenID does not belong to this AppID.",
    "Solution": "Check the OpenID."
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
