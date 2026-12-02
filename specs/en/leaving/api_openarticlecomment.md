# Enable Comments for Mass-Sent Articles

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: openArticleComment

This API is used to enable the comment feature for mass-sent articles. The Official Account must have the comment (message) permission.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/comment/open?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.comment.open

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
    "Description": "The msg_data_id returned by the mass-send operation."
  },
  {
    "Parameter": "index",
    "Type": "number",
    "Required": "No",
    "Description": "For multiple articles, this specifies the index of the target article (starting from 0). If not provided, the first article associated with the msg_data_id is the default target."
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
    "Description": "Error Description"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "msg_data_id": 123456,
  "index": 0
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
    "Solution": "The system is busy. Please wait a moment and try again."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect, or the access_token is invalid when obtaining it. Developers should verify the correctness of the AppSecret or ensure that the API is being called for the appropriate Official Account."
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "The daily frequency limit for API calls has been exceeded. You can call the clear_quota API to restore the call quota."
  },
  {
    "Error Code": "88000",
    "Error Description": "without comment privilege",
    "Solution": "No comment permission."
  },
  {
    "Error Code": "88001",
    "Error Description": "msg_data is not exists",
    "Solution": "The article does not exist."
  },
  {
    "Error Code": "88002",
    "Error Description": "article is limit for safety",
    "Solution": "The article contains sensitive information."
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
