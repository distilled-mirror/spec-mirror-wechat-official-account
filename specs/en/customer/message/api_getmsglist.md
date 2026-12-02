# Retrieve Chat History

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getMsgList

This API is used to retrieve customer service chat history.

In the returned chat history, images, voice messages, and videos are displayed as the text [image], [voice], and [video], respectively. For image messages that are highly likely to contain important information, an image retrieval URL will be provided later.

1. The query time range cannot exceed 24 hours.
2. A maximum of 10,000 records can be retrieved per request.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/customservice/msgrecord/getmsglist?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 1, 6, 19, 100-101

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

None

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "recordlist",
    "Type": "objarray",
    "Description": "Message content."
  },
  {
    "Parameter": "number",
    "Type": "number",
    "Description": "Number of messages."
  },
  {
    "Parameter": "msgid",
    "Type": "number",
    "Description": "Message ID."
  }
]
```

">

### Res.recordlist(Array) `Object Payload`

Message content.

```json
[
  {
    "Parameter": "openid",
    "Type": "string",
    "Description": "User OpenID."
  },
  {
    "Parameter": "opercode",
    "Type": "number",
    "Description": "Operation code. 2002 (customer service sends message), 2003 (customer service receives message)."
  },
  {
    "Parameter": "text",
    "Type": "string",
    "Description": "Chat history."
  },
  {
    "Parameter": "time",
    "Type": "number",
    "Description": "Operation time."
  },
  {
    "Parameter": "worker",
    "Type": "string",
    "Description": "Full customer service account. Format: account prefix@Official Account WeChat ID."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "starttime": 1464710400,
  "endtime": 1464796800,
  "msgid": 1,
  "number": 10000
}
```

Response Example

``` json
{
  "recordlist": [
    {
      "openid": "oDF3iY9WMaswOPWjCIp_f3Bnpljk",
      "opercode": 2002,
      "text": "Hello, I am test1 from customer service.",
      "time": 1464710500,
      "worker": "test1@test"
    }
  ],
  "number": 10000,
  "msgid": 20165258
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "65400",
    "Error Description": "please enable new custom service or wait for a while if you have enabled",
    "Solution": "The new version of the customer service feature is not enabled or upgraded to."
  },
  {
    "Error Code": "65416",
    "Error Description": "param invalid  please check",
    "Solution": "Invalid query parameters."
  },
  {
    "Error Code": "65417",
    "Error Description": "it is too long from the starttime to endtime",
    "Solution": "The query time range exceeds the limit."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "✔",
    "Official Account": "Certified Only",
    "Service Account": "Certified Only",
    "Mini Game": "✔"
  }
]
```

- ✔：This account type can call this API。
- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
