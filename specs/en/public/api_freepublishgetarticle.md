# Retrieve published rich media content

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: freepublishGetarticle

This API is used to retrieve published rich media content.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/freepublish/getarticle?access_token=ACCESS_TOKEN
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
    "Parameter": "article_id",
    "Type": "string",
    "Required": "Yes",
    "Example": "ARTICLE_ID",
    "Description": "The article_id of the draft to retrieve."
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "news_item",
    "Type": "objarray",
    "Description": "The collection of rich media content."
  },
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

">

### Res.news_item(Array) `Object Payload`

The collection of rich media content.

```json
[
  {
    "Parameter": "title",
    "Type": "string",
    "Description": "Title"
  },
  {
    "Parameter": "author",
    "Type": "string",
    "Description": "Author"
  },
  {
    "Parameter": "digest",
    "Type": "string",
    "Description": "The digest of the rich media message. Only single-item messages have a digest; this field is empty for multi-item messages. If this field is not provided, the first 54 characters of the content will be used by default."
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Description": "The specific content of the rich media message. HTML tags are supported. The content must be less than 20,000 characters, less than 1MB, and JavaScript will be removed. Image URLs must be obtained via the \"Upload Image in Rich Media Message\" API to get the URL. External image URLs will be filtered. For image messages, only plain text and certain special feature tags (such as products) are supported, with a maximum of 50 products."
  },
  {
    "Parameter": "content_source_url",
    "Type": "string",
    "Description": "The original content URL of the rich media message, i.e., the URL after clicking \"Read Original\"."
  },
  {
    "Parameter": "thumb_media_id",
    "Type": "string",
    "Description": "The MediaID of the cover image material for the rich media message (must be a permanent MediaID)."
  },
  {
    "Parameter": "thumb_url",
    "Type": "string",
    "Description": "The URL of the cover image for the rich media message."
  },
  {
    "Parameter": "need_open_comment",
    "Type": "number",
    "Description": "Whether to enable comments. 0 for disabled (default), 1 for enabled."
  },
  {
    "Parameter": "only_fans_can_comment",
    "Type": "number",
    "Description": "Whether only fans can comment. 0 for all users (default), 1 for fans only."
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Description": "The temporary link for the draft."
  },
  {
    "Parameter": "is_deleted",
    "Type": "boolean",
    "Description": "Whether this rich media content has been deleted."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "article_id": "ARTICLE_ID"
}
```

Response Example

``` json
{
  "news_item": [
    {
      "title": "TITLE",
      "author": "AUTHOR",
      "digest": "DIGEST",
      "content": "CONTENT",
      "content_source_url": "CONTENT_SOURCE_URL",
      "thumb_media_id": "THUMB_MEDIA_ID",
      "thumb_url": "THUMB_URL",
      "show_cover_pic": 1,
      "need_open_comment": 0,
      "only_fans_can_comment": 0,
      "url": "URL",
      "is_deleted": false
    }
  ]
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
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "The API feature is not authorized. Please ensure the Official Account/Service Account has obtained access to this API. You can check API permissions in the \"WeChat MP Official Website - Developer Center\"."
  },
  {
    "Error Code": "53600",
    "Error Description": "Invalid Article ID",
    "Solution": "Invalid article ID"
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

Note: Starting from July 2025, API access permissions will be revoked for individual account holders, unverified enterprise account holders, and accounts not supporting verification.
