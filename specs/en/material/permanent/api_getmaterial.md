# Get Permanent Material

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getMaterial

This API is used to retrieve the detailed information of a permanent material based on its media_id.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/material/get_material?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.material.get

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 3, 11, 18, 30-31, 100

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
    "Parameter": "media_id",
    "Type": "string",
    "Required": "Yes",
    "Example": "MEDIA_ID",
    "Description": "The media_id of the material to be retrieved."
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
    "Description": "Article material content."
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Description": "Title of the video material."
  },
  {
    "Parameter": "description",
    "Type": "string",
    "Description": "Description of the video material."
  },
  {
    "Parameter": "down_url",
    "Type": "string",
    "Description": "Video download URL."
  }
]
```

">

### Res.news_item(Array) `Object Payload`

Article material content.

```json
[
  {
    "Parameter": "title",
    "Type": "string",
    "Description": "Title of the article."
  },
  {
    "Parameter": "thumb_media_id",
    "Type": "string",
    "Description": "Media ID of the cover image for the article (must be a permanent media_id)."
  },
  {
    "Parameter": "show_cover_pic",
    "Type": "number",
    "Description": "Whether to display the cover. 0 means false (not displayed), 1 means true (displayed)."
  },
  {
    "Parameter": "author",
    "Type": "string",
    "Description": "Author."
  },
  {
    "Parameter": "digest",
    "Type": "string",
    "Description": "Summary of the article. Only single-article messages have a summary; for multiple articles, this field is empty."
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Description": "Specific content of the article. Supports HTML tags. Must be less than 20,000 characters and 1MB in size. JavaScript will be removed."
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Description": "URL of the article page."
  },
  {
    "Parameter": "content_source_url",
    "Type": "string",
    "Description": "URL of the original article, i.e., the link opened after clicking \"Read Original\"."
  }
]
```

## 4. Notes

For material types other than articles and videos, the response directly contains the material content. Developers can save it as a file themselves.

## 5. Code Example

### 5.1 Example request for article material.

Request Example

``` json
{
  "media_id": "MEDIA_ID"
}
```

Response Example

``` json
{
  "news_item": [
    {
      "title": "TITLE",
      "thumb_media_id": "THUMB_MEDIA_ID",
      "show_cover_pic": 1,
      "author": "AUTHOR",
      "digest": "DIGEST",
      "content": "CONTENT",
      "url": "URL",
      "content_source_url": "CONTENT_SOURCE_URL"
    }
  ]
}
```

### 5.2 Example response for video material.

Request Example

``` json
{
  "media_id": "MEDIA_ID"
}
```

Response Example

``` json
{
  "title":TITLE,
  "description":DESCRIPTION,
  "down_url":DOWN_URL,
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System is busy. Please try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Error in AppSecret when obtaining access_token, or access_token is invalid. Please verify the correctness of the AppSecret or ensure you are calling the API for the correct Official Account."
  },
  {
    "Error Code": "40007",
    "Error Description": "invalid media_id",
    "Solution": "Invalid media ID."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "✔",
    "Official Account": "✔",
    "Service Account": "✔",
    "Mini Game": "✔"
  }
]
```

- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
