# Delete Mass Message

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: deleteMassMsg

After mass sending, you can delete the mass message at any time via this API.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/message/mass/delete?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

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
    "Parameter": "msg_id",
    "Type": "number",
    "Required": "No",
    "Description": "The ID of the sent message."
  },
  {
    "Parameter": "article_idx",
    "Type": "number",
    "Required": "Yes",
    "Description": "The position of the content to be deleted within the message. The first article is indexed as 1. If this field is left empty or set to 0, all content will be deleted."
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Required": "No",
    "Description": "The URL of the content to be deleted. This parameter is only effective if \u0000INLINECODE_2\u0000 is not specified."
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
    "Description": "Error message"
  }
]
```

## 4. Notes

1. Either `msg_id` or `url` must be provided. If both are present, only `msg_id` is valid.
2. `article_idx` is only effective when `msg_id` is provided.
3. Only messages sent via API and successfully delivered can be deleted.
4. Deleting a message invalidates the body content. Users who have already received the message can still see the message card locally.
5. You can only delete article and video messages via mass sending. Other message types cannot be deleted once sent.
6. If multiple mass sends contain the same article, deleting one instance will invalidate the content, causing all mass sends of that article to be deleted.

## 5. Code Example

Request Example

``` json
{
   "msg_id":30124,
   "article_idx":2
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
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "\"ok\" refers to the state transitioning from abnormal to normal. \"in a normal state\" refers to being in a normal state inherently."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The \u0000INLINECODE_9\u0000 is invalid or not the latest obtained. Developers should verify the validity of the \u0000INLINECODE_10\u0000."
  },
  {
    "Error Code": "40008",
    "Error Description": "invalid message type",
    "Solution": "Invalid message type"
  },
  {
    "Error Code": "40059",
    "Error Description": "invalid msg id",
    "Solution": "Incorrect parameter value for \u0000INLINECODE_11\u0000"
  },
  {
    "Error Code": "40060",
    "Error Description": "invalid article idx",
    "Solution": "Invalid \u0000INLINECODE_12\u0000 specified when deleting a single article"
  },
  {
    "Error Code": "40065",
    "Error Description": "invalid msg status",
    "Solution": "Article status is abnormal. Deletion is not allowed."
  },
  {
    "Error Code": "40101",
    "Error Description": "missing parameter",
    "Solution": "Missing required parameter"
  },
  {
    "Error Code": "40204",
    "Error Description": "can not delete wash or rumor article",
    "Solution": "Deletion of rewritten content or rumor articles is not allowed"
  },
  {
    "Error Code": "41001",
    "Error Description": "access_token missing",
    "Solution": "Missing \u0000INLINECODE_13\u0000 parameter"
  },
  {
    "Error Code": "42001",
    "Error Description": "access_token expired",
    "Solution": "\u0000INLINECODE_14\u0000 has expired. Please check the validity period of the \u0000INLINECODE_15\u0000. For details on the mechanism, refer to \"Basic Support - Get access_token\"."
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "Daily API call limit exceeded"
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "API feature is not authorized. Please ensure that the Official Account/Service Account has access to this API. You can check API permissions in \"Official Account Platform Website - Developer Center\"."
  },
  {
    "Error Code": "48004",
    "Error Description": "api forbidden for irregularities view detail on mp.weixin.qq.com",
    "Solution": "API is banned. Please log in to mp.weixin.qq.com for details."
  },
  {
    "Error Code": "50002",
    "Error Description": "user limited",
    "Solution": "User is restricted. This may be due to the user account being frozen or deregistered."
  },
  {
    "Error Code": "61004",
    "Error Description": "access clientip is not registered",
    "Solution": "Third-party platform outbound IP is not set."
  },
  {
    "Error Code": "9500001",
    "Error Description": "delete same article at the same time",
    "Solution": "Please try again later"
  },
  {
    "Error Code": "268488001",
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
