# Get Draft Details

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getDraft

After creating a new draft, you can download it using this API.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/draft/get?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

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
    "Parameter": "media_id",
    "Type": "string",
    "Required": "Yes",
    "Example": "MEDIA_ID",
    "Description": "The **media_id** of the draft to be retrieved."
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
    "Description": "List of article assets"
  }
]
```

">

### Res.news_item(Array) `Object Payload`

List of article assets

```json
[
  {
    "Parameter": "article_type",
    "Type": "string",
    "Description": "Article type. Options include image-text message (**news**) and image message (**newspic**). If not specified, the default is image-text message (**news**)."
  },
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
    "Description": "Digest of the image-text message. Only single-article image-text messages have a digest; this field is empty for multi-article messages. If this field is left blank, the first 54 characters of the body content are retrieved by default."
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Description": "The specific content of the image-text message. Supports HTML tags. Must be less than 20,000 characters and 1 MB in size. JavaScript (JS) will be removed. Image URLs must be obtained from the \"Get URL for Images in Article\" API. External image URLs will be filtered out. Image messages support plain text and specific feature tags only, such as products. The number of products cannot exceed 50."
  },
  {
    "Parameter": "content_source_url",
    "Type": "string",
    "Description": "The original URL of the image-text message, i.e., the URL navigated to after clicking \"Read Original\"."
  },
  {
    "Parameter": "thumb_media_id",
    "Type": "string",
    "Description": "The asset ID of the cover image for the image-text message (must be a permanent MediaID)."
  },
  {
    "Parameter": "need_open_comment",
    "Type": "number",
    "Description": "Whether to enable comments. 0: No (default), 1: Yes."
  },
  {
    "Parameter": "only_fans_can_comment",
    "Type": "number",
    "Description": "Whether only fans can comment. 0: All users can comment (default), 1: Only fans can comment."
  },
  {
    "Parameter": "image_info",
    "Type": "object",
    "Description": "Image-related information for image messages. A maximum of 20 images are allowed, with the first image serving as the cover image."
  },
  {
    "Parameter": "cover_info",
    "Type": "object",
    "Description": "Cover information. Applicable to both image-text messages (**news**) and image messages (**newspic**)."
  },
  {
    "Parameter": "product_info",
    "Type": "object",
    "Description": "Product information"
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Description": "Temporary link for the draft"
  }
]
```

__image_info">

### Res.news_item(Array).image_info `Object Payload`

Image-related information for image messages. A maximum of 20 images are allowed, with the first image serving as the cover image.

```json
[
  {
    "Parameter": "image_list",
    "Type": "objarray",
    "Description": "Image list"
  }
]
```

__image_info__image_list">

### Res.news_item(Array).image_info.image_list `Object Payload`

Image list

```json
[
  {
    "Parameter": "image_media_id",
    "Type": "string",
    "Description": "The asset ID of the image in the image message (must be a permanent MediaID)."
  }
]
```

__cover_info">

### Res.news_item(Array).cover_info `Object Payload`

Cover information. Applicable to both image-text messages (**news**) and image messages (**newspic**).

```json
[
  {
    "Parameter": "crop_percent_list",
    "Type": "objarray",
    "Description": "Cover cropping information. A plane coordinate system is established with the top-left corner of the image as (0,0) and the bottom-right corner as (1,1). The coordinates of the top-left corner of the cropping area are x1, y1, and the coordinates of the bottom-right corner are x2, y2."
  }
]
```

__cover_info__crop_percent_list">

### Res.news_item(Array).cover_info.crop_percent_list `Object Payload`

Cover cropping information. A plane coordinate system is established with the top-left corner of the image as (0,0) and the bottom-right corner as (1,1). The coordinates of the top-left corner of the cropping area are x1, y1, and the coordinates of the bottom-right corner are x2, y2.

```json
[
  {
    "Parameter": "ratio",
    "Type": "string",
    "Description": "Cropping ratio. Includes three specifications: \"1_1\", \"16_9\", and \"2.35_1\"."
  },
  {
    "Parameter": "x1",
    "Type": "string",
    "Description": "X-coordinate of the top-left corner of the cropping area."
  },
  {
    "Parameter": "y1",
    "Type": "string",
    "Description": "Y-coordinate of the top-left corner of the cropping area."
  },
  {
    "Parameter": "x2",
    "Type": "string",
    "Description": "X-coordinate of the bottom-right corner of the cropping area."
  },
  {
    "Parameter": "y2",
    "Type": "string",
    "Description": "Y-coordinate of the bottom-right corner of the cropping area."
  }
]
```

__product_info">

### Res.news_item(Array).product_info `Object Payload`

Product information

```json
[
  {
    "Parameter": "footer_product_info",
    "Type": "object",
    "Description": "Insert product-related information at the end of the article"
  }
]
```

__product_info__footer_product_info">

### Res.news_item(Array).product_info.footer_product_info `Object Payload`

Insert product-related information at the end of the article

```json
[
  {
    "Parameter": "product_key",
    "Type": "string",
    "Description": "Product key"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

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
            "article_type":"news",
            "title":TITLE,
            "author":AUTHOR,
            "digest":DIGEST,
            "content":CONTENT,
            "content_source_url":CONTENT_SOURCE_URL,
            "thumb_media_id":THUMB_MEDIA_ID,
            "show_cover_pic":0,
            "need_open_comment":0,
            "only_fans_can_comment":0,
            "cover_info":{
                "crop_percent_list":[
                    {
                        "ratio":"2.35_1",
                        "x1":"0.1945",
                        "y1":"0",
                        "x2":"1",
                        "y2":"0.5236"
                    },
                    {
                        "ratio":"1_1",
                        "x1":"0",
                        "y1":"0",
                        "x2":"1",
                        "y2":"1"
                    }
                ]
            },
            "url":URL
        },
        {
            "article_type":"newspic",
            "title":TITLE,
            "content":CONTENT,
            "thumb_media_id":THUMB_MEDIA_ID,
            "need_open_comment":0,
            "only_fans_can_comment":0,
            "image_info":{
                "image_list":[
                    {
                        "image_media_id":IMAGE_MEDIA_ID
                    }
                ]
            },
            "cover_info":{
                "crop_percent_list":[
                    {
                        "ratio":"1_1",
                        "x1":"0.166454",
                        "y1":"0",
                        "x2":"0.833545",
                        "y2":"1"
                    }
                ]
            },
            "product_info": {
                "footer_product_info": {
                    "product_key":PRODUCT_KEY
                }
            },
            "url":URL
        }
    ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40007",
    "Error Description": "invalid media_id",
    "Solution": "Invalid MediaID"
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
