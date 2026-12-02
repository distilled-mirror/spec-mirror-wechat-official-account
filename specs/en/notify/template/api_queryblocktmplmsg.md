# Query Intercepted Template Messages

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: queryBlockTmplMsg

This API is used to query intercepted template messages.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/wxa/sec/queryblocktmplmsg?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 7, 100-101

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
    "Parameter": "tmpl_msg_id",
    "Type": "string",
    "Required": "Yes",
    "Example": "f9KbMio42Ks3kzLwPP1aDkl2k98avIFbPtdLJ_yY7QY",
    "Description": "The ID of the intercepted template message."
  },
  {
    "Parameter": "largest_id",
    "Type": "number",
    "Required": "Yes",
    "Example": "0",
    "Description": "The largest ID from the previous page's query results, used for pagination. Pass 0 for the first query."
  },
  {
    "Parameter": "limit",
    "Type": "number",
    "Required": "Yes",
    "Example": "100",
    "Description": "The page size for the query. The maximum value is 100."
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
  },
  {
    "Parameter": "msginfo",
    "Type": "object",
    "Description": "Message information."
  }
]
```

### Res.msginfo `Object Payload`

Message information.

```json
[
  {
    "Parameter": "id",
    "Type": "string",
    "Description": "Unique record ID. Used as \u0000INLINECODE_4\u0000 for subsequent queries."
  },
  {
    "Parameter": "tmpl_msg_id",
    "Type": "string",
    "Description": "The ID of the intercepted template message."
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Description": "The title of the template message."
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Description": "The content of the template message."
  },
  {
    "Parameter": "send_timestamp",
    "Type": "number",
    "Description": "The timestamp when the message was sent."
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Description": "The OpenID of the target user to whom the message was sent."
  }
]
```

## 4. Notes

The maximum number of records per page is 100.

## 5. Code Example

Request Example

``` json
{
  "tmpl_msg_id": "f9KbMio42Ks3kzLwPP1aDkl2k98avIFbPtdLJ_yY7QY",
  "largest_id": 0,
  "limit": 100
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "msginfo": {
    "id": 2,
    "tmpl_msg_id": "HFmHVgm58MAURBrS71k41100-MaDOWVdjAGaBrgLIls",
    "title": "Test Title",
    "content": "Test Content",
    "send_timestamp": 1788796187,
    "openid": "oxx6ZuPvZLe1VC-jdQSBPAGS-KUQ"
  }
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Certified Only)」 account type calls. Other account types cannot call unless otherwise specified.
