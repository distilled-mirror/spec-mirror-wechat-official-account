# Get Follower List

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getFans

This API is used to retrieve the list of followers. The follower list consists of a series of OpenIDs (encrypted WeChat IDs, where each user has a unique OpenID for each Official Account).

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/cgi-bin/user/get?access_token=ACCESS_TOKEN&next_openid=OPENID
```

### Cloud Call

- Call Method: officialAccount.user.getList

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
  },
  {
    "Parameter": "next_openid",
    "Type": "string",
    "Required": "No",
    "Example": "OPENID",
    "Description": "The last OpenID of the previous batch. If left empty, retrieval starts from the beginning."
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
    "Parameter": "total",
    "Type": "number",
    "Description": "Total number of users following this Official Account"
  },
  {
    "Parameter": "count",
    "Type": "number",
    "Description": "Number of OpenIDs retrieved. The maximum value is 10,000"
  },
  {
    "Parameter": "data",
    "Type": "object",
    "Description": "List data, containing a list of OpenIDs"
  },
  {
    "Parameter": "next_openid",
    "Type": "string",
    "Description": "The OpenID of the next user in the list after retrieval"
  }
]
```

### Res.data `Object Payload`

List data, containing a list of OpenIDs

```json
[
  {
    "Parameter": "openid",
    "Type": "array",
    "Description": "User's unique ID"
  }
]
```

## 4. Notes

1. A single API call can retrieve up to 10,000 follower OpenIDs. Multiple calls can be made to meet the requirement.
2. In the final response, `next_openid` may be empty, indicating the end of the list.

## 5. Code Example

### 5.1 First retrieval of the follower list

Request Example

``` bash
https://api.weixin.qq.com/cgi-bin/user/get?access_token=ACCESS_TOKEN
```

Response Example

``` json
{
  "total":23000,
  "count":10000,
  "data":{"
     openid":[
        "OPENID1",
        "OPENID2",
        ...,
        "OPENID10000"
     ]
   },
   "next_openid":"OPENID10000"
}
```

### 5.2 Retrieval of an intermediate batch via pagination

Request Example

``` bash
https://api.weixin.qq.com/cgi-bin/user/get?access_token=ACCESS_TOKEN&next_openid=NEXT_OPENID1
```

Response Example

``` json
{
   "total":23000,
   "count":10000,
   "data":{
     "openid":[
       "OPENID10001",
       "OPENID10002",
       ...,
       "OPENID20000"
     ]
   },
   "next_openid":"OPENID20000"
}
```

### 5.3 Final batch retrieval via pagination

Request Example

``` bash
https://api.weixin.qq.com/cgi-bin/user/get?access_token=ACCESS_TOKEN&next_openid=NEXT_OPENID2
```

Response Example

``` json
{
   "total":23000,
   "count":3000,
   "data":{"
       "openid":[
         "OPENID20001",
         "OPENID20002",
         "...",
         "OPENID23000"
       ]
   },
   "next_openid":""
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System is busy. Please have the developer try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "\u0000INLINECODE_5\u0000 is invalid or not the most recently obtained \u0000INLINECODE_6\u0000. Please have the developer verify the validity of the \u0000INLINECODE_7\u0000."
  },
  {
    "Error Code": "40003",
    "Error Description": "invalid openid",
    "Solution": "Invalid OpenID. Please have the developer verify whether the user (associated with this OpenID) is following the Official Account, or whether the OpenID belongs to another Official Account."
  },
  {
    "Error Code": "40013",
    "Error Description": "invalid appid",
    "Solution": "Invalid AppID"
  },
  {
    "Error Code": "41001",
    "Error Description": "access_token missing",
    "Solution": "Missing \u0000INLINECODE_8\u0000 parameter."
  },
  {
    "Error Code": "42001",
    "Error Description": "access_token expired",
    "Solution": "\u0000INLINECODE_9\u0000 has expired. Please check the validity period of the \u0000INLINECODE_10\u0000. Refer to the detailed mechanism description of \u0000INLINECODE_11\u0000 in Basic Support - Get \u0000INLINECODE_12\u0000."
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "Daily API call limit exceeded."
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "API feature not authorized. Please verify that the Official Account/Service Account has obtained access to this API. You can check API permissions in the \"Official Platform Website - Developer Center.\""
  },
  {
    "Error Code": "50002",
    "Error Description": "user limited",
    "Solution": "User is restricted. The user account may be frozen or deleted."
  },
  {
    "Error Code": "61004",
    "Error Description": "access clientip is not registered",
    "Solution": "Third-party platform outbound IP not configured."
  },
  {
    "Error Code": "61007",
    "Error Description": "api is unauthorized to component",
    "Solution": "The corresponding permission set has not yet been authorized to the third-party platform."
  },
  {
    "Error Code": "61016",
    "Error Description": "function category of API need be confirmed by component",
    "Solution": ""
  },
  {
    "Error Code": "268487002",
    "Error Description": "system busy, please try later",
    "Solution": "System is busy. Please try again later."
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
