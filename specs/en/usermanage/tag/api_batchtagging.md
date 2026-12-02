# Bulk-tag users

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: batchTagging

This API is used to tag multiple users in bulk.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/tags/members/batchtagging?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.tags.batchTagging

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
    "Parameter": "openid_list",
    "Type": "array",
    "Required": "Yes",
    "Description": "List of fans' OpenIDs, up to 50."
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

Currently, the tag feature supports up to 20 tags per user for Official Accounts.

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
    "Solution": "The system is busy. Developers, please try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The \u0000INLINECODE_3\u0000 is invalid or not the most recently obtained one. Developers, please verify the validity of the \u0000INLINECODE_4\u0000."
  },
  {
    "Error Code": "40003",
    "Error Description": "invalid openid",
    "Solution": "Invalid OpenID. Developers, please verify if the user (corresponding to the OpenID) has followed the Official Account, or if the OpenID belongs to another Official Account."
  },
  {
    "Error Code": "40032",
    "Error Description": "invalid openid list size",
    "Solution": "Invalid length of the OpenID list."
  },
  {
    "Error Code": "41001",
    "Error Description": "access_token missing",
    "Solution": "Missing \u0000INLINECODE_5\u0000 parameter."
  },
  {
    "Error Code": "42001",
    "Error Description": "access_token expired",
    "Solution": "The \u0000INLINECODE_6\u0000 has expired. Please check the expiration of the \u0000INLINECODE_7\u0000. For detailed information on the \u0000INLINECODE_8\u0000 mechanism, refer to \"Basic Support - Get access_token\"."
  },
  {
    "Error Code": "44002",
    "Error Description": "empty post data",
    "Solution": "The passed parameter is empty."
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "The daily call limit for this API has been exceeded."
  },
  {
    "Error Code": "45011",
    "Error Description": "api minute-quota reach limit  mustslower  retry next minute",
    "Solution": "API calls are too frequent. Please wait a moment and try again."
  },
  {
    "Error Code": "45059",
    "Error Description": "can not tagging one user too much",
    "Solution": "The number of tags applied to a fan has exceeded the limit (i.e., more than 20)."
  },
  {
    "Error Code": "45159",
    "Error Description": "invalid tag id",
    "Solution": "Invalid tag."
  },
  {
    "Error Code": "45169",
    "Error Description": "openid much req",
    "Solution": "This is usually caused by concurrent tagging/untagging operations on the same OpenID."
  },
  {
    "Error Code": "45171",
    "Error Description": "some openid fail",
    "Solution": "The \u0000INLINECODE_9\u0000 will contain the failed OpenIDs. You may attempt to retry for these OpenIDs."
  },
  {
    "Error Code": "47001",
    "Error Description": "post data format error",
    "Solution": "Invalid parameter format."
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "The API is not authorized. Please ensure the Official Account/Service Account has obtained this API access. You can check API permissions in the \"WeChat MP Website - Developer Center\"."
  },
  {
    "Error Code": "49003",
    "Error Description": "not match openid with appid",
    "Solution": "The provided OpenID does not belong to this AppID."
  },
  {
    "Error Code": "50002",
    "Error Description": "user limited",
    "Solution": "The user is restricted, possibly because their account has been frozen or cancelled."
  },
  {
    "Error Code": "50005",
    "Error Description": "user is unsubscribed",
    "Solution": "The user has not followed the Official Account."
  },
  {
    "Error Code": "61007",
    "Error Description": "api is unauthorized to component",
    "Solution": "The corresponding permission set has not been authorized to the third-party platform."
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
