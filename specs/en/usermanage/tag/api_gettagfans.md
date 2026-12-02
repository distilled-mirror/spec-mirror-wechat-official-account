# Get the fan list under a tag

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getTagFans

This API is used to retrieve the list of fans associated with a specific tag.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/user/tag/get?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.tags.getUsers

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
    "Example": "ACCESS_TOKEN",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "tagid",
    "Type": "number",
    "Required": "No",
    "Description": "Tag ID"
  },
  {
    "Parameter": "next_openid",
    "Type": "string",
    "Required": "No",
    "Description": "The OPENID from which to start retrieval. If not specified, retrieval starts from the beginning."
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "count",
    "Type": "number",
    "Description": "The number of fans to retrieve in this request"
  },
  {
    "Parameter": "data",
    "Type": "object",
    "Description": "Fan data under the tag"
  },
  {
    "Parameter": "next_openid",
    "Type": "string",
    "Description": "The openid of the last user in the retrieved list"
  }
]
```

### Res.data `Object Payload`

Fan data under the tag

```json
[
  {
    "Parameter": "openid",
    "Type": "array",
    "Description": "List of fan openids"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{   
  "tagid" : 134,   
  "next_openid":""
} 
```

Response Example

``` json
{  
    "count":2,
    "data":{
      "openid":[  
        "ocYxcuAEy30bX0NXmGn4ypqx3tI0",    
        "ocYxcuBt0mRugKZ7tGAHPnUaOW7Y"
      ]  
    },  
    "next_openid":"ocYxcuBt0mRugKZ7tGAHPnUaOW7Y"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System is busy. Please try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Incorrect AppSecret when obtaining access_token, or invalid access_token. Please verify the correctness of the AppSecret, or check whether you are calling the API for the correct Official Account."
  },
  {
    "Error Code": "40003",
    "Error Description": "invalid openid",
    "Solution": "Invalid OpenID. Please verify whether the user (associated with this OpenID) is following the Official Account, or whether it belongs to a different Official Account."
  },
  {
    "Error Code": "45159",
    "Error Description": "invalid tag id",
    "Solution": "Invalid tag_id"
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
