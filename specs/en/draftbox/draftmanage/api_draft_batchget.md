# Get Draft List

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: draft_batchget

After adding a new draft, you can use this API to retrieve the list of drafts.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/draft/batchget?access_token=ACCESS_TOKEN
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
    "Parameter": "offset",
    "Type": "number",
    "Required": "Yes",
    "Example": "0",
    "Description": "The offset position from which to return the full material list. 0 indicates returning from the first material."
  },
  {
    "Parameter": "count",
    "Type": "number",
    "Required": "Yes",
    "Example": "10",
    "Description": "The number of materials to return. The value must be between 1 and 20."
  },
  {
    "Parameter": "no_content",
    "Type": "number",
    "Required": "No",
    "Example": "1",
    "Description": "1 indicates that the content field is not returned, 0 indicates normal return. Default is 0."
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
    "Description": "The total number of draft materials."
  },
  {
    "Parameter": "item_count",
    "Type": "number",
    "Description": "The number of materials retrieved in this call."
  },
  {
    "Parameter": "item",
    "Type": "objarray",
    "Description": "Material list."
  }
]
```

">

### Res.item(Array) `Object Payload`

Material list.

```json
[
  {
    "Parameter": "media_id",
    "Type": "string",
    "Description": "The ID of the article message."
  },
  {
    "Parameter": "content",
    "Type": "object",
    "Description": "The content of the article message."
  },
  {
    "Parameter": "update_time",
    "Type": "number",
    "Description": "The update time of the article message."
  }
]
```

__content">

### Res.item(Array).content `Object Payload`

The content of the article message.

```json
[
  {
    "Parameter": "news_item",
    "Type": "objarray",
    "Description": "List of article contents."
  }
]
```

__content__news_item">

### Res.item(Array).content.news_item `Object Payload`

List of article contents.

```json
[
  {
    "Parameter": "article_type",
    "Type": "string",
    "Description": "The type of article. Options include article message (news) and image message (newspic). If not specified, the default is article message (news)."
  },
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
    "Description": "The digest of the article message. Only single-article messages have a digest; multi-article messages leave this field empty. If this field is not filled, the first 54 characters of the body text are used by default."
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Description": "The specific content of the article message. HTML tags are supported. It must be less than 20,000 characters and less than 1M in size. JavaScript will be removed here. Image URLs must be obtained via the \"Get URL for Image in Article Message\" API. External image URLs will be filtered. For image messages, only plain text and certain special feature tags (such as products) are supported, and the number of products cannot exceed 50."
  },
  {
    "Parameter": "content_source_url",
    "Type": "string",
    "Description": "The original URL of the article message, i.e., the URL after clicking \"Read Original\"."
  },
  {
    "Parameter": "thumb_media_id",
    "Type": "string",
    "Description": "The media ID of the cover image material for the article message (must be a permanent MediaID)."
  },
  {
    "Parameter": "need_open_comment",
    "Type": "number",
    "Description": "Whether to open comments: 0 for no (default), 1 for yes."
  },
  {
    "Parameter": "only_fans_can_comment",
    "Type": "number",
    "Description": "Whether only fans can comment: 0 for everyone can comment (default), 1 for only fans can comment."
  },
  {
    "Parameter": "image_info",
    "Type": "object",
    "Description": "Related information for images in image messages. The maximum number of images is 20, and the first image serves as the cover."
  },
  {
    "Parameter": "cover_info",
    "Type": "object",
    "Description": "Cover information. Applicable to both article messages (news) and image messages (newspic)."
  },
  {
    "Parameter": "product_info",
    "Type": "object",
    "Description": "Product information."
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Description": "The temporary link for the draft."
  }
]
```

__content__news_item__image_info">

### Res.item(Array).content.news_item.image_info `Object Payload`

Related information for images in image messages. The maximum number of images is 20, and the first image serves as the cover.

```json
[
  {
    "Parameter": "image_list",
    "Type": "objarray",
    "Description": "Image list."
  }
]
```

__content__news_item__image_info__image_list">

### Res.item(Array).content.news_item.image_info.image_list `Object Payload`

Image list.

```json
[
  {
    "Parameter": "image_media_id",
    "Type": "string",
    "Description": "The media ID of the image material in the image message (must be a permanent MediaID)."
  }
]
```

__content__news_item__cover_info">

### Res.item(Array).content.news_item.cover_info `Object Payload`

Cover information. Applicable to both article messages (news) and image messages (newspic).

```json
[
  {
    "Parameter": "crop_percent_list",
    "Type": "objarray",
    "Description": "Cover cropping information. A planar coordinate system is established with the top-left corner (0,0) and bottom-right corner (1,1) of the image as references. The top-left corner of the cropping area has coordinates x1, y1, and the bottom-right corner has coordinates x2, y2."
  }
]
```

__content__news_item__cover_info__crop_percent_list">

### Res.item(Array).content.news_item.cover_info.crop_percent_list `Object Payload`

Cover cropping information. A planar coordinate system is established with the top-left corner (0,0) and bottom-right corner (1,1) of the image as references. The top-left corner of the cropping area has coordinates x1, y1, and the bottom-right corner has coordinates x2, y2.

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
    "Description": "The horizontal coordinate of the top-left corner of the cropping area."
  },
  {
    "Parameter": "y1",
    "Type": "string",
    "Description": "The vertical coordinate of the top-left corner of the cropping area."
  },
  {
    "Parameter": "x2",
    "Type": "string",
    "Description": "The horizontal coordinate of the bottom-right corner of the cropping area."
  },
  {
    "Parameter": "y2",
    "Type": "string",
    "Description": "The vertical coordinate of the bottom-right corner of the cropping area."
  }
]
```

__content__news_item__product_info">

### Res.item(Array).content.news_item.product_info `Object Payload`

Product information.

```json
[
  {
    "Parameter": "footer_product_info",
    "Type": "object",
    "Description": "Product-related information inserted at the end of the message."
  }
]
```

__content__news_item__product_info__footer_product_info">

### Res.item(Array).content.news_item.product_info.footer_product_info `Object Payload`

Product-related information inserted at the end of the message.

```json
[
  {
    "Parameter": "product_key",
    "Type": "string",
    "Description": "Product key."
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
  "no_content": 1
}
```

Response Example

``` json
{
    "total_count":TOTAL_COUNT,
    "item_count":ITEM_COUNT,
    "item":[
        {
            "media_id":MEDIA_ID,
            "content": {
                "news_item" : [
                    {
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
            },
            "update_time": UPDATE_TIME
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
    "Error Description": "Success.",
    "Solution": "\"ok\" refers to becoming normal from an abnormal state, while \"in a normal state\" refers to being normal from the start.\nEND"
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
