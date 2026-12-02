# Retrieve the list of permanent media

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: batchGetMaterial

Retrieves the list of permanent media by category. This includes media created by the Official Account in the media management module on the official website.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/material/batchget_material?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.material.batchGetMaterial

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 11, 100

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
    "Parameter": "type",
    "Type": "string",
    "Required": "Yes",
    "Example": "image",
    "Description": "The type of media: image, video, voice, or news (image-text).",
    "Enum": "image\nvideo\nvoice\nnews"
  },
  {
    "Parameter": "offset",
    "Type": "number",
    "Required": "Yes",
    "Example": "0",
    "Description": "The offset index from which to start returning media from the full list. 0 indicates starting from the first media item.",
    "Enum": "-"
  },
  {
    "Parameter": "count",
    "Type": "number",
    "Required": "Yes",
    "Example": "20",
    "Description": "The number of media items to return, with a value between 1 and 20.",
    "Enum": "-"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "item",
    "Type": "objarray",
    "Description": "Multiple image-text messages."
  },
  {
    "Parameter": "total_count",
    "Type": "number",
    "Description": "The total number of media items of this type."
  },
  {
    "Parameter": "item_count",
    "Type": "number",
    "Description": "The number of media items retrieved in this call."
  }
]
```

">

### Res.item(Array) `Object Payload`

Multiple image-text messages.

```json
[
  {
    "Parameter": "media_id",
    "Type": "string",
    "Description": "Message ID."
  },
  {
    "Parameter": "content",
    "Type": "object",
    "Description": "Image-text message content."
  },
  {
    "Parameter": "update_time",
    "Type": "number",
    "Description": "Update date."
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Description": "The name of the image, voice, or video media."
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Description": "The URL of the image, voice, or video media."
  }
]
```

__content">

### Res.item(Array).content `Object Payload`

Image-text message content.

```json
[
  {
    "Parameter": "news_item",
    "Type": "objarray",
    "Description": "One or more articles within an image-text message."
  }
]
```

__content__news_item">

### Res.item(Array).content.news_item `Object Payload`

One or more articles within an image-text message.

```json
[
  {
    "Parameter": "title",
    "Type": "string",
    "Description": "The title of the image-text message."
  },
  {
    "Parameter": "author",
    "Type": "string",
    "Description": "The author."
  },
  {
    "Parameter": "digest",
    "Type": "string",
    "Description": "The summary of the image-text message. Only single article messages have summaries; this field is empty for multi-article messages."
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Description": "The specific content of the image-text message. Supports HTML tags. Must be less than 20,000 characters and less than 1MB. JavaScript will be removed in this field."
  },
  {
    "Parameter": "content_source_url",
    "Type": "string",
    "Description": "The URL of the original article for the image-text message, i.e., the URL after clicking \"Read Original\"."
  },
  {
    "Parameter": "thumb_media_id",
    "Type": "string",
    "Description": "The material ID of the cover image for the image-text message (must be a permanent media ID)."
  },
  {
    "Parameter": "show_cover_pic",
    "Type": "number",
    "Description": "Whether to display the cover: 0 is false (do not display), 1 is true (display)."
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Description": "The URL of the image-text page. Alternatively, if the retrieved list is an image media list, this field contains the image URL."
  },
  {
    "Parameter": "thumb_url",
    "Type": "string",
    "Description": "The material ID of the cover image for the image-text message (must be a permanent media ID)."
  }
]
```

## 4. Notes

1. Includes image-text messages, voice, videos, and other media created on the Official Platform website.
2. Temporary media cannot be retrieved via this API.
3. Requires HTTPS protocol.

## 5. Code Example

### 5.1 Retrieve image-text media.

Request Example

``` json
{
  "type": "news",
  "offset": 0,
  "count": 20
}
```

Response Example

``` json
{
  "total_count": 100,
  "item_count": 20,
  "item": [
    {
      "media_id": "MEDIA_ID",
      "content": {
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
      },
      "update_time": 1620000000
    }
  ]
}
```

### 5.2 Retrieve image media.

Request Example

``` json
{
  "type": "image",
  "offset": 0,
  "count": 10
}
```

Response Example

``` json
{
  "total_count": 50,
  "item_count": 10,
  "item": [
    {
      "media_id": "MEDIA_ID",
      "name": "IMAGE.jpg",
      "update_time": 1620000000,
      "url": "http://mmbiz.qpic.cn/xxx"
    }
  ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "The system is busy. Please wait and try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Error occurred when retrieving the access_token due to an incorrect AppSecret or an invalid access_token. Please verify the correctness of the AppSecret or ensure you are calling the API for the correct Official Account."
  },
  {
    "Error Code": "40004",
    "Error Description": "invalid media type",
    "Solution": "Invalid media file type."
  },
  {
    "Error Code": "40007",
    "Error Description": "invalid media_id",
    "Solution": "Invalid media ID error."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "✔",
    "Service Account": "✔"
  }
]
```

- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
