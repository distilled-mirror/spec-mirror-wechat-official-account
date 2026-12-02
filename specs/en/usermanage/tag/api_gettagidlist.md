# Get the user's tag list

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getTagidList

This API is used to retrieve the list of tags for a follower.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/tags/getidlist?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.tags.getUserTagList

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
    "Parameter": "openid",
    "Type": "string",
    "Required": "Yes",
    "Example": "ocYxcuBt0mRugKZ7tGAHPnUaOW7Y",
    "Description": "The user's openid"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "tagid_list",
    "Type": "numarray",
    "Description": "The user's tag list"
  },
  {
    "Parameter": "errcode",
    "Type": "number",
    "Description": "Error code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error description"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "openid" : "ocYxcuBt0mRugKZ7tGAHPnUaOW7Y"
} 
```

Response Example

``` json
{
  "tagid_list":[134, 2]
} 
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "The system is busy. Developers are advised to retry later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or not the most recently obtained one. Developers should verify the validity of the access_token."
  },
  {
    "Error Code": "40003",
    "Error Description": "invalid openid",
    "Solution": "Invalid OpenID. Developers should verify whether the OpenID (user) is following the Official Account or belongs to another Official Account."
  },
  {
    "Error Code": "41001",
    "Error Description": "access_token missing",
    "Solution": "The access_token parameter is missing."
  },
  {
    "Error Code": "42001",
    "Error Description": "access_token expired",
    "Solution": "The access_token has expired. Check the validity period of the access_token. Refer to the detailed mechanism description of access_token in Basic Support - Get access_token."
  },
  {
    "Error Code": "43004",
    "Error Description": "require subscribe",
    "Solution": "This openid is not following the current account."
  },
  {
    "Error Code": "44002",
    "Error Description": "empty post data",
    "Solution": "The provided parameter is empty."
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "Exceeded the daily API call limit."
  },
  {
    "Error Code": "47001",
    "Error Description": "post data format error",
    "Solution": "Parameter format error."
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "The API feature is not authorized. Ensure that the Official Account/Service Account has been granted this API. You can check API permissions in the \"Official Account Website - Developer Center\"."
  },
  {
    "Error Code": "49003",
    "Error Description": "not match openid with appid",
    "Solution": "The provided openid does not belong to this AppID."
  },
  {
    "Error Code": "50002",
    "Error Description": "user limited",
    "Solution": "The user is restricted. The user account may have been frozen or deregistered."
  },
  {
    "Error Code": "61007",
    "Error Description": "api is unauthorized to component",
    "Solution": "The corresponding permission set has not been authorized to the third-party platform yet."
  },
  {
    "Error Code": "61016",
    "Error Description": "function category of API need be confirmed by component",
    "Solution": ""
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
