# Update Draft

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: draft_update

This interface is used to modify image-text or image message drafts.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/draft/update?access_token=ACCESS_TOKEN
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
    "Example": "ACCESS_TOKEN",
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
    "Description": "The ID of the image-text message to be modified"
  },
  {
    "Parameter": "index",
    "Type": "number",
    "Required": "Yes",
    "Example": "0",
    "Description": "The position of the article to be updated within the image-text message (this field is only meaningful for messages with multiple articles). The first article is indexed as 0."
  },
  {
    "Parameter": "articles",
    "Type": "object",
    "Required": "Yes",
    "Example": "-",
    "Description": "Image-text information"
  }
]
```

### Body.articles `Object Payload`

Image-text information

```json
[
  {
    "Parameter": "article_type",
    "Type": "string",
    "Required": "No",
    "Description": "Article type. Options include image-text message (news) and image message (newspic). If not specified, it defaults to image-text message (news)."
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Required": "Yes",
    "Description": "Title"
  },
  {
    "Parameter": "author",
    "Type": "string",
    "Required": "No",
    "Description": "Author"
  },
  {
    "Parameter": "digest",
    "Type": "string",
    "Required": "No",
    "Description": "Summary of the image-text message. Only single-article image-text messages have a summary; it is empty for multi-article messages. If this field is not provided, the first 54 characters of the body are extracted by default."
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Required": "Yes",
    "Description": "The specific content of the image-text message. HTML tags are supported. The content must be less than 20,000 characters and 1 MB in size. JavaScript (JS) is removed. Image URLs must be obtained via the \"Upload image within image-text message to get URL\" interface. External image URLs will be filtered. For image messages, only plain text and certain special function tags (such as products) are supported, with a maximum of 50 products."
  },
  {
    "Parameter": "content_source_url",
    "Type": "string",
    "Required": "No",
    "Description": "The original link of the image-text message, i.e., the URL after clicking \"Read Original\"."
  },
  {
    "Parameter": "thumb_media_id",
    "Type": "string",
    "Required": "No",
    "Description": "The material ID of the cover image for the image-text message (must be a permanent MediaID)."
  },
  {
    "Parameter": "need_open_comment",
    "Type": "number",
    "Required": "No",
    "Description": "Whether to enable comments. 0 for disabled (default), 1 for enabled."
  },
  {
    "Parameter": "only_fans_can_comment",
    "Type": "number",
    "Required": "No",
    "Description": "Whether only fans can comment. 0 for all users can comment (default), 1 for only fans can comment."
  },
  {
    "Parameter": "image_info",
    "Type": "object",
    "Required": "Yes",
    "Description": "Image-related information for image messages. The maximum number of images is 20, and the first image serves as the cover."
  },
  {
    "Parameter": "cover_info",
    "Type": "object",
    "Required": "No",
    "Description": "Cover information. Applicable to both image-text messages (news) and image messages (newspic)."
  },
  {
    "Parameter": "product_info",
    "Type": "object",
    "Required": "No",
    "Description": "Product information"
  }
]
```

### Body.articles.image_info `Object Payload`

Image-related information for image messages. The maximum number of images is 20, and the first image serves as the cover.

```json
[
  {
    "Parameter": "image_list",
    "Type": "objarray",
    "Required": "Yes",
    "Description": "Image list"
  }
]
```

">

### Body.articles.image_info.image_list(Array) `Object Payload`

Image list

```json
[
  {
    "Parameter": "image_media_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "The material ID of the image in an image message (must be a permanent MediaID)."
  }
]
```

### Body.articles.cover_info `Object Payload`

Cover information. Applicable to both image-text messages (news) and image messages (newspic).

```json
[
  {
    "Parameter": "crop_percent_list",
    "Type": "objarray",
    "Required": "No",
    "Description": "Cover crop information. A 2D coordinate system is established with the top-left corner (0,0) and bottom-right corner (1,1) of the image. Enter the coordinates of the top-left corner of the crop area in x1 and y1, and the coordinates of the bottom-right corner in x2 and y2."
  }
]
```

">

### Body.articles.cover_info.crop_percent_list(Array) `Object Payload`

Cover crop information. A 2D coordinate system is established with the top-left corner (0,0) and bottom-right corner (1,1) of the image. Enter the coordinates of the top-left corner of the crop area in x1 and y1, and the coordinates of the bottom-right corner in x2 and y2.

```json
[
  {
    "Parameter": "ratio",
    "Type": "string",
    "Required": "No",
    "Description": "Crop ratio. Image-text messages (news) only support \"2.35_1\" and \"1_1\"; image messages (newspic) support \"1_1\", \"16_9\", and \"2.35_1\"."
  },
  {
    "Parameter": "x1",
    "Type": "string",
    "Required": "No",
    "Description": "The x-coordinate (horizontal) of the top-left corner of the crop area"
  },
  {
    "Parameter": "y1",
    "Type": "string",
    "Required": "No",
    "Description": "The y-coordinate (vertical) of the top-left corner of the crop area"
  },
  {
    "Parameter": "x2",
    "Type": "string",
    "Required": "No",
    "Description": "The x-coordinate (horizontal) of the bottom-right corner of the crop area"
  },
  {
    "Parameter": "y2",
    "Type": "string",
    "Required": "No",
    "Description": "The y-coordinate (vertical) of the bottom-right corner of the crop area"
  }
]
```

### Body.articles.product_info `Object Payload`

Product information

```json
[
  {
    "Parameter": "footer_product_info",
    "Type": "object",
    "Required": "No",
    "Description": "Insert product-related information at the end of the text."
  }
]
```

### Body.articles.product_info.footer_product_info `Object Payload`

Insert product-related information at the end of the text.

```json
[
  {
    "Parameter": "product_key",
    "Type": "string",
    "Required": "No",
    "Description": "Product key"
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

No special notes for this API

## 5. Code Example

### 5.1 Update image-text message draft

Request Example

``` json
{
    "media_id":MEDIA_ID,
    "index":INDEX,
    "articles":{
        "article_type":"news",
        "title":TITLE,
        "author":AUTHOR,
        "digest":DIGEST,
        "content":CONTENT,
        "content_source_url":CONTENT_SOURCE_URL,
        "thumb_media_id":THUMB_MEDIA_ID,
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
        }
    }
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

### 5.2 Update image message draft

Request Example

``` json
{
    "media_id":MEDIA_ID,
    "index":INDEX,
    "articles":{
        "article_type":"newspic",
        "title":TITLE,
        "content":CONTENT,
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
                // If there are crop requirements for other ratios, you can continue to fill them in here
            ]
        },
        "product_info": {
            "footer_product_info": {
                "product_key":PRODUCT_KEY
            }
        }
    }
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
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  },
  {
    "Error Code": "40114",
    "Error Description": "invalid index value",
    "Solution": ""
  },
  {
    "Error Code": "41039",
    "Error Description": "invalid content_source_url",
    "Solution": ""
  },
  {
    "Error Code": "45166",
    "Error Description": "invalid content",
    "Solution": ""
  },
  {
    "Error Code": "53404",
    "Error Description": "The account's selling capability is restricted",
    "Solution": "Please remove the product and try again"
  },
  {
    "Error Code": "53405",
    "Error Description": "There is an error in the inserted product information",
    "Solution": "Please check the parameters and product status"
  },
  {
    "Error Code": "53406",
    "Error Description": "Please activate selling capability first",
    "Solution": ""
  },
  {
    "Error Code": "88000",
    "Error Description": "without comment privilege",
    "Solution": ""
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
