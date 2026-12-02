# Reply to Comments

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: replycomment

This API is used to reply to comments.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/comment/reply/add?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.comment.reply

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
    "Description": "The \u0000INLINECODE_2\u0000 returned by the mass sending operation."
  },
  {
    "Parameter": "index",
    "Type": "number",
    "Required": "No",
    "Description": "If there are multiple graphic articles, use this parameter to specify which one to target (starting from 0). If omitted, the operation defaults to the first graphic article associated with this \u0000INLINECODE_3\u0000."
  },
  {
    "Parameter": "user_comment_id",
    "Type": "number",
    "Required": "Yes",
    "Description": "Comment ID."
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Required": "Yes",
    "Description": "Reply content."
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
  "msg_data_id" : MSG_DATA_ID,
  "index": 0,
  "user_comment_id": COMMENT_ID,
  "content": "Content"
} 
```

Response Example

``` json
{ 
  "errcode": 0,
  "errmsg" : ""
} 
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "Daily API call limit exceeded."
  },
  {
    "Error Code": "88000",
    "Error Description": "without comment privilege",
    "Solution": "No permission to comment."
  },
  {
    "Error Code": "88001",
    "Error Description": "msg_data is not exists",
    "Solution": "The specified graphic article does not exist."
  },
  {
    "Error Code": "88005",
    "Error Description": "already reply",
    "Solution": "Already replied."
  },
  {
    "Error Code": "88007",
    "Error Description": "reply content beyond max len or content len is zero",
    "Solution": "Reply exceeds length limit or is empty (length is 0)."
  },
  {
    "Error Code": "88008",
    "Error Description": "comment is not exists",
    "Solution": "The specified comment does not exist."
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
