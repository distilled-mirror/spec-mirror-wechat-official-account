# Batch Remove Tags from Users

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: batchUntagging

This API is used to batch remove tags from multiple users.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/tags/members/batchuntagging?access_token=ACCESS_TOKEN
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
    "Description": "List of follower OpenIDs"
  },
  {
    "Parameter": "tagid",
    "Type": "number",
    "Required": "Yes",
    "Description": "Tag ID"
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
  "openid_list" : [
    "ocYxcuAEy30bX0NXmGn4ypqx3tI0",     
    "ocYxcuBt0mRugKZ7tGAHPnUaOW7Y"
  ],   
  "tagid" : 134
} 
```

Response Example

``` json
{  
  "errcode":0,   
  "errmsg":"ok"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "The system is busy. Developers are advised to wait a moment and try again."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or is not the latest obtained access_token. Developers should verify the validity of the access_token."
  },
  {
    "Error Code": "40003",
    "Error Description": "invalid openid",
    "Solution": "Invalid OpenID. Developers should verify whether the OpenID (user) has followed the Official Account, or if it belongs to a different Official Account."
  },
  {
    "Error Code": "40032",
    "Error Description": "invalid openid list size",
    "Solution": "Invalid length of the OpenID list"
  },
  {
    "Error Code": "41001",
    "Error Description": "access_token missing",
    "Solution": "Missing access_token parameter"
  },
  {
    "Error Code": "42001",
    "Error Description": "access_token expired",
    "Solution": "The access_token has expired. Please check the validity period of the access_token. Refer to the detailed description of the access_token mechanism in \"Basic Support - Get access_token\"."
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "Exceeded the daily API call limit"
  },
  {
    "Error Code": "45011",
    "Error Description": "api minute-quota reach limit  mustslower  retry next minute",
    "Solution": "API calls are too frequent. Please wait a moment and try again."
  },
  {
    "Error Code": "45159",
    "Error Description": "invalid tag id",
    "Solution": "Invalid tag"
  },
  {
    "Error Code": "45169",
    "Error Description": "openid much req",
    "Solution": "This is generally caused by concurrent tag assignment or removal for the same OpenID."
  },
  {
    "Error Code": "45171",
    "Error Description": "some openid fail",
    "Solution": "The fail_openid_list will list the failed OpenIDs. You may attempt to retry with them."
  },
  {
    "Error Code": "47001",
    "Error Description": "post data format error",
    "Solution": "Parameter format error"
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "The API function is not authorized. Please ensure that the Official Account/Service Account has access to this API. You can check API permissions in the \"Official Account Platform Website - Developer Center\"."
  },
  {
    "Error Code": "49003",
    "Error Description": "not match openid with appid",
    "Solution": "The passed OpenID does not belong to this AppID."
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
