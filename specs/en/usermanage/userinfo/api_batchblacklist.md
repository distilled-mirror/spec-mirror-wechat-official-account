# Blacklist Users

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: batchBlacklist

This API is used to blacklist a batch of users. The blacklist consists of a list of OpenIDs (encrypted WeChat IDs; each user has a unique OpenID for each Official Account).

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/tags/members/batchblacklist?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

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
    "Parameter": "openid_list",
    "Type": "array",
    "Required": "Yes",
    "Description": "List of OpenIDs to be blacklisted"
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
    "Description": "Error Code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error Message"
  }
]
```

## 4. Notes

Up to 20 users can be blacklisted per call

## 5. Code Example

Request Example

``` json
{
 "openid_list":["OPENID1”,” OPENID2”]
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
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System is busy. Please have the developer wait and try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or not the most recently obtained one. Please have the developer verify the validity of the access_token."
  },
  {
    "Error Code": "40003",
    "Error Description": "invalid openid",
    "Solution": "Invalid OpenID. Please have the developer verify if the user has followed the Official Account or if this is an OpenID from another Official Account."
  },
  {
    "Error Code": "40032",
    "Error Description": "invalid openid list size",
    "Solution": "Adjust the number of OpenIDs"
  },
  {
    "Error Code": "41001",
    "Error Description": "access_token missing",
    "Solution": "Missing access_token parameter"
  },
  {
    "Error Code": "42001",
    "Error Description": "access_token expired",
    "Solution": "access_token has expired. Please check the validity period of the access_token. Refer to \"Basic Support - Get access_token\" for detailed mechanism descriptions regarding the access_token"
  },
  {
    "Error Code": "44002",
    "Error Description": "empty post data",
    "Solution": "Passed parameters are empty"
  },
  {
    "Error Code": "47001",
    "Error Description": "data format error",
    "Solution": "Failed to parse JSON/XML content; missing parameters in POST data. Please check, correct, and retry."
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "API feature is not authorized. Please ensure the Official Account/Service Account has obtained permission for this API. You can check API permissions in the \"MP Official Website - Developer Center.\""
  },
  {
    "Error Code": "49003",
    "Error Description": "not match openid with appid",
    "Solution": "The provided OpenID does not belong to this AppID"
  },
  {
    "Error Code": "50002",
    "Error Description": "user limited",
    "Solution": "User is restricted, possibly because the user account has been frozen or deactivated"
  },
  {
    "Error Code": "61016",
    "Error Description": "function category of API need be confirmed by component",
    "Solution": ""
  },
  {
    "Error Code": "268487001",
    "Error Description": "system busy, please try later",
    "Solution": "Please try again later"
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
