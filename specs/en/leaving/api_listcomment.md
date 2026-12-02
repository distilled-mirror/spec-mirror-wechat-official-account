# View the comment data of a specified article

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: listComment

This API is used to view the comment data of a specified article.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/comment/list?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.comment.list

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 7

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
    "Parameter": "msg_data_id",
    "Type": "number",
    "Required": "Yes",
    "Description": "The msg_data_id returned by the mass message."
  },
  {
    "Parameter": "index",
    "Type": "number",
    "Required": "No",
    "Description": "For multiple articles, use this parameter to specify the index of the article, starting from 0. If omitted, it defaults to returning the first article for this msg_data_id."
  },
  {
    "Parameter": "begin",
    "Type": "number",
    "Required": "Yes",
    "Description": "Starting position"
  },
  {
    "Parameter": "count",
    "Type": "number",
    "Required": "Yes",
    "Description": "Number of items to retrieve (requests with a value >= 50 will be rejected)"
  },
  {
    "Parameter": "type",
    "Type": "number",
    "Required": "Yes",
    "Description": "type=0: Normal comments & featured comments; type=1: Normal comments; type=2: Featured comments"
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
  },
  {
    "Parameter": "comment",
    "Type": "objarray",
    "Description": "Comment list"
  },
  {
    "Parameter": "total",
    "Type": "number",
    "Description": "Total number of comments"
  }
]
```

">

### Res.comment(Array) `Object Payload`

Comment list

```json
[
  {
    "Parameter": "user_comment_id",
    "Type": "number",
    "Description": "User comment ID"
  },
  {
    "Parameter": "create_time",
    "Type": "number",
    "Description": "Comment time"
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Description": "Comment content"
  },
  {
    "Parameter": "comment_type",
    "Type": "number",
    "Description": "Whether the comment is featured. 0 indicates not featured, 1 indicates featured."
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Description": "openid. If the user commented using a non-WeChat identity, openid will not be returned."
  },
  {
    "Parameter": "reply",
    "Type": "object",
    "Description": "Reply information"
  }
]
```

__reply">

### Res.comment(Array).reply `Object Payload`

Reply information

```json
[
  {
    "Parameter": "content",
    "Type": "string",
    "Description": "Reply content"
  },
  {
    "Parameter": "create_time",
    "Type": "number",
    "Description": "Reply time"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{ 
  "msg_data_id" : MSG_DATA_ID,
  "index" : 0,
  "begin": 0,
  "count": 40,
  "type" : 0
} 
```

Response Example

``` json
{ 
    "errcode": 0, 
    "errmsg": "ok", 
    "total": TOTAL,
    "comment": [{ 
        "user_comment_id" : USER_COMMENT_ID,
        "openid": OPENID                         //openid, if the user commented using a non-WeChat identity, openid will not be returned
        "create_time": CREATE_TIME,
        "content": CONTENT,
        "comment_type": IS_ELECTED,
        "reply": { 
                "content": CONTENT,
                "create_time" : CREATE_TIME
            } 
        }] 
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
    "Solution": "AppSecret error when obtaining access_token, or the access_token is invalid. Developers should carefully verify the correctness of the AppSecret or check whether the API is being called for the appropriate Official Account."
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "The daily call frequency limit has been exceeded. You can call the clear_quota API to restore the call quota."
  },
  {
    "Error Code": "88000",
    "Error Description": "without comment privilege",
    "Solution": ""
  },
  {
    "Error Code": "88010",
    "Error Description": "count range error. cout  50",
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
