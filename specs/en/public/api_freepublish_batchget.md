# Retrieve the List of Published Messages

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: freepublish_batchget

This API is used to retrieve the list of successfully published messages.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/freepublish/batchget?access_token=ACCESS_TOKEN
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
    "Parameter": "offset",
    "Type": "number",
    "Required": "Yes",
    "Example": "0",
    "Description": "Start returning from this offset position in all assets. 0 indicates returning from the first asset."
  },
  {
    "Parameter": "count",
    "Type": "number",
    "Required": "Yes",
    "Example": "10",
    "Description": "The number of assets to return. The value ranges from 1 to 20."
  },
  {
    "Parameter": "no_content",
    "Type": "number",
    "Required": "No",
    "Example": "0",
    "Description": "1 indicates not returning the \u0000INLINECODE_2\u0000 field, 0 indicates normal return. Default is 0."
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "total_count",
    "Type": "number",
    "Description": "The total number of successfully published assets."
  },
  {
    "Parameter": "item_count",
    "Type": "number",
    "Description": "The number of assets retrieved in this call."
  },
  {
    "Parameter": "item",
    "Type": "objarray",
    "Description": "List of graphic message items."
  }
]
```

">

### Res.item(Array) `Object Payload`

List of graphic message items.

```json
[
  {
    "Parameter": "article_id",
    "Type": "string",
    "Description": "The ID of the successfully published graphic message."
  },
  {
    "Parameter": "content",
    "Type": "object",
    "Description": "The content of the graphic message."
  },
  {
    "Parameter": "update_time",
    "Type": "number",
    "Description": "The update time of the graphic message."
  }
]
```

__content">

### Res.item(Array).content `Object Payload`

The content of the graphic message.

```json
[
  {
    "Parameter": "news_item",
    "Type": "objarray",
    "Description": "List of graphic content items."
  }
]
```

__content__news_item">

### Res.item(Array).content.news_item `Object Payload`

List of graphic content items.

```json
[
  {
    "Parameter": "title",
    "Type": "string",
    "Description": "Title."
  },
  {
    "Parameter": "author",
    "Type": "string",
    "Description": "Author."
  },
  {
    "Parameter": "digest",
    "Type": "string",
    "Description": "The summary of the graphic message. Only single-article messages have a summary; this field is empty for multiple-article messages. If this field is not filled in, the first 54 characters of the body text are captured by default."
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Description": "The specific content of the graphic message. HTML tags are supported. It must be less than 20,000 characters and 1MB in size. JS will be removed. Image URLs must be obtained from the \"Get URL for images uploaded in graphic messages\" API. External image URLs will be filtered out. Image messages support only plain text and certain special feature tags (such as products), and the number of products cannot exceed 50."
  },
  {
    "Parameter": "content_source_url",
    "Type": "string",
    "Description": "The source URL of the graphic message, i.e., the URL after clicking \"Read Original\"."
  },
  {
    "Parameter": "thumb_media_id",
    "Type": "string",
    "Description": "The cover image media ID of the graphic message (must be a permanent MediaID)."
  },
  {
    "Parameter": "thumb_url",
    "Type": "string",
    "Description": "The cover image URL of the graphic message."
  },
  {
    "Parameter": "need_open_comment",
    "Type": "number",
    "Description": "Whether to enable comments. 0 for disabled (default), 1 for enabled."
  },
  {
    "Parameter": "only_fans_can_comment",
    "Type": "number",
    "Description": "Whether only fans can comment. 0 for all users can comment (default), 1 for only fans can comment."
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Description": "The temporary link of the draft."
  },
  {
    "Parameter": "is_deleted",
    "Type": "boolean",
    "Description": "Whether this graphic message has been deleted."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "offset": 0,
  "count": 10,
  "no_content": 0
}
```

Response Example

``` json
{
  "total_count": 100,
  "item_count": 10,
  "item": [
    {
      "article_id": "ARTICLE_ID_1",
      "content": {
        "news_item": [
          {
            "title": "Sample Title",
            "author": "Author Name",
            "digest": "Summary Content",
            "content": "HTML Content",
            "content_source_url": "https://example.com/source",
            "thumb_media_id": "MEDIA_ID_123",
            "show_cover_pic": 1,
            "need_open_comment": 0,
            "only_fans_can_comment": 0,
            "url": "https://example.com/article",
            "is_deleted": false
          }
        ]
      },
      "update_time": 1627891234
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
    "Solution": "\u0000INLINECODE_7\u0000 refers to the status changing from abnormal to normal, whereas \u0000INLINECODE_8\u0000 indicates that it was originally in a normal state."
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "The API function is not authorized. Please ensure that the Official Account/Service Account has obtained permission for this API. You can check API permissions in the \"MP Platform Website - Developer Center\"."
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

Note: Starting from July 2025, individual account entities, unverified enterprise account entities, and accounts that do not support verification will have their API call permissions revoked.
