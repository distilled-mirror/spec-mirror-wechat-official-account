# Publish Status Query

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: freepublish_get

This API is used to query the status and details of a publishing task.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/freepublish/get?access_token=ACCESS_TOKEN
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
    "Parameter": "publish_id",
    "Type": "string",
    "Required": "Yes",
    "Example": "100000001",
    "Description": "Publishing task ID"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "publish_id",
    "Type": "string",
    "Description": "Publishing task ID"
  },
  {
    "Parameter": "publish_status",
    "Type": "number",
    "Description": "Publish status (0: Success, 1: Publishing, 2: Originality check failed, 3: General failure, 4: Platform review rejected, 5: All articles deleted by the user after success, 6: All articles blocked by the system after success)"
  },
  {
    "Parameter": "article_id",
    "Type": "string",
    "Description": "The \u0000INLINECODE_3\u0000 of the article when successful"
  },
  {
    "Parameter": "article_detail",
    "Type": "object",
    "Description": "Article details"
  },
  {
    "Parameter": "fail_idx",
    "Type": "numarray",
    "Description": "Failed article ID"
  }
]
```

### Res.article_detail `Object Payload`

Article details

```json
[
  {
    "Parameter": "count",
    "Type": "number",
    "Description": "Returns the number of articles when the publish status is 0 (i.e., successful)"
  },
  {
    "Parameter": "item",
    "Type": "objarray",
    "Description": "Returns the article details when the publish status is 0 (i.e., successful)"
  }
]
```

">

### Res.article_detail.item(Array) `Object Payload`

Returns the article details when the publish status is 0 (i.e., successful)

```json
[
  {
    "Parameter": "idx",
    "Type": "number",
    "Description": "The ID corresponding to the article"
  },
  {
    "Parameter": "article_url",
    "Type": "string",
    "Description": "The permanent link to the article"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

### 5.1 Success example

Request Example

``` json
{
  "publish_id": "100000001"
}
```

Response Example

``` json
{
  "publish_id": "100000001",
  "publish_status": 0,
  "article_id": "ARTICLE_ID",
  "article_detail": {
    "count": 1,
    "item": [
      {
        "idx": 1,
        "article_url": "ARTICLE_URL"
      }
    ]
  },
  "fail_idx": []
}
```

### 5.2 Publishing example

Request Example

``` json
{
  "publish_id": "100000001"
}
```

Response Example

``` json
{
  "publish_id": "100000001",
  "publish_status": 1,
  "fail_idx": [1]
}
```

### 5.3 Originality review failure example

Request Example

``` json
{
  "publish_id": "100000001"
}
```

Response Example

``` json
{
  "publish_id": "100000001",
  "publish_status": 2,
  "fail_idx": [
    1,
    2
  ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential",
    "Solution": "Invalid calling credential"
  },
  {
    "Error Code": "40002",
    "Error Description": "invalid argument",
    "Solution": "Invalid parameter"
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "The API feature is not authorized. Please ensure that the Official Account or Service Account has obtained access to this API. You can check API permissions in \"Official Account Website - Developer Center\"."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "Certified Only",
    "Service Account": "✔"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.

Note: Starting from July 2025, the API calling permissions will be revoked for individual entity accounts, unverified corporate entity accounts, and accounts that do not support verification.
