# Add New Draft

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: draft_add

This API is used to add frequently used media to the draft box.

1. Media uploaded to the draft box will be removed from the draft box after it is mass-sent or published.
2. New drafts can also be viewed and managed in the Draft Box section on the Official Platform website.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/draft/add?access_token=ACCESS_TOKEN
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
    "Parameter": "articles",
    "Type": "objarray",
    "Required": "Yes",
    "Description": "Collection of rich media articles"
  }
]
```

">

### Body.articles(Array) `Object Payload`

Collection of rich media articles

```json
[
  {
    "Parameter": "article_type",
    "Type": "string",
    "Required": "No",
    "Description": "Article type. Available types are Rich Media (news) and Image Message (newspic). If not specified, it defaults to Rich Media (news)"
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Required": "Yes",
    "Description": "Title. The total length must not exceed 32 characters. Do not use Unicode escape format. The system will automatically handle encoding issues. That is, do not input expressions like \"\\u4f5c\\u8005\\u540d\"; simply pass the string directly."
  },
  {
    "Parameter": "author",
    "Type": "string",
    "Required": "No",
    "Description": "Author. The total length must not exceed 16 characters. Do not use Unicode escape format. The system will automatically handle encoding issues. That is, do not input expressions like \"\\u4f5c\\u8005\\u540d\"; simply pass the string directly."
  },
  {
    "Parameter": "digest",
    "Type": "string",
    "Required": "No",
    "Description": "Digest of the rich media article. The total length must not exceed 120 characters. Only single rich media articles have a digest; this field is empty for multiple articles. If this field is not filled, the system will default to grabbing the first 54 characters of the body content."
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Required": "Yes",
    "Description": "Specific content of the rich media article. HTML tags are supported. It must be less than 20,000 characters, less than 1MB, and JS will be removed here. Image URLs must be obtained from the \"Upload Image in Rich Media Message to Get URL\" API. External image URLs will be filtered. Image messages support plain text and some special function tags, such as products. The number of products cannot exceed 50"
  },
  {
    "Parameter": "content_source_url",
    "Type": "string",
    "Required": "No",
    "Description": "Source URL of the rich media article. The size must not exceed 1 kb, which is the URL after clicking \"Read Original Article\""
  },
  {
    "Parameter": "thumb_media_id",
    "Type": "string",
    "Required": "No",
    "Description": "Required when article_type is Rich Media (news). The media material ID of the cover image (must be a permanent MediaID)"
  },
  {
    "Parameter": "need_open_comment",
    "Type": "number",
    "Required": "No",
    "Description": "Whether to open comments. 0 for off (default), 1 for on"
  },
  {
    "Parameter": "only_fans_can_comment",
    "Type": "number",
    "Required": "No",
    "Description": "Whether only fans can comment. 0 for everyone can comment (default), 1 for only fans can comment"
  },
  {
    "Parameter": "image_info",
    "Type": "object",
    "Required": "Yes",
    "Description": "Image-related information in image messages. The maximum number of images is 20. The first image is the cover image"
  },
  {
    "Parameter": "cover_info",
    "Type": "object",
    "Required": "No",
    "Description": "Cover information. Applicable to both Rich Media (news) and Image Messages (newspic)"
  },
  {
    "Parameter": "product_info",
    "Type": "object",
    "Required": "No",
    "Description": "Product information"
  }
]
```

__image_info">

### Body.articles(Array).image_info `Object Payload`

Image-related information in image messages. The maximum number of images is 20. The first image is the cover image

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

__image_info__image_list">

### Body.articles(Array).image_info.image_list `Object Payload`

Image list

```json
[
  {
    "Parameter": "image_media_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Image material ID in image messages (must be a permanent MediaID)"
  }
]
```

__cover_info">

### Body.articles(Array).cover_info `Object Payload`

Cover information. Applicable to both Rich Media (news) and Image Messages (newspic)

```json
[
  {
    "Parameter": "crop_percent_list",
    "Type": "objarray",
    "Required": "No",
    "Description": "Cover cropping information. Establish a planar coordinate system with the top-left corner of the image (0,0) and the bottom-right corner (1,1). Fill in the top-left coordinates of the cropping area as x1, y1, and the bottom-right coordinates as x2, y2"
  }
]
```

__cover_info__crop_percent_list">

### Body.articles(Array).cover_info.crop_percent_list `Object Payload`

Cover cropping information. Establish a planar coordinate system with the top-left corner of the image (0,0) and the bottom-right corner (1,1). Fill in the top-left coordinates of the cropping area as x1, y1, and the bottom-right coordinates as x2, y2

```json
[
  {
    "Parameter": "ratio",
    "Type": "string",
    "Required": "No",
    "Description": "Cropping ratio. Rich Media (news) only supports \"2.35_1\" and \"1_1\"; Image Messages (newspic) support \"1_1\", \"16_9\", and \"2.35_1\""
  },
  {
    "Parameter": "x1",
    "Type": "string",
    "Required": "No",
    "Description": "X-coordinate of the top-left corner of the cropping area"
  },
  {
    "Parameter": "y1",
    "Type": "string",
    "Required": "No",
    "Description": "Y-coordinate of the top-left corner of the cropping area"
  },
  {
    "Parameter": "x2",
    "Type": "string",
    "Required": "No",
    "Description": "X-coordinate of the bottom-right corner of the cropping area"
  },
  {
    "Parameter": "y2",
    "Type": "string",
    "Required": "No",
    "Description": "Y-coordinate of the bottom-right corner of the cropping area"
  }
]
```

__product_info">

### Body.articles(Array).product_info `Object Payload`

Product information

```json
[
  {
    "Parameter": "footer_product_info",
    "Type": "object",
    "Required": "No",
    "Description": "Insert product-related information at the end of the article"
  }
]
```

__product_info__footer_product_info">

### Body.articles(Array).product_info.footer_product_info `Object Payload`

Insert product-related information at the end of the article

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
    "Parameter": "media_id",
    "Type": "string",
    "Description": "Identifier obtained after upload (must not exceed 128 characters)"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
    "articles": [
        // Rich Media structure
        {
            "article_type":"news",
            "title":TITLE,
            "author":"Maidooduo",// Please convert \uXXXX format encoding to actual characters before input.
            "digest":DIGEST,
            "content":CONTENT,
            "content_source_url":CONTENT_SOURCE_URL,
            "thumb_media_id":"R7Ifp6ogGOmtr3u-l6KIJfD6AX2foQ7Ktp4flZtYJbtO2H-Tmfg4xO0sl9mh9ByJ",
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
        },
        // Image Message structure
        {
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
                    // If there are cropping needs for other ratios, you can continue to fill them in here
                ]
            },
            "product_info": {
                "footer_product_info": {
                    "product_key":PRODUCT_KEY
                }
            }
        }
    ]
}
```

Response Example

``` json
{
  "media_id": "MEDIA_ID"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "53404",
    "Error Description": "Account has been restricted from e-commerce capabilities",
    "Solution": "Please delete the product and retry"
  },
  {
    "Error Code": "53405",
    "Error Description": "Error in inserting product information",
    "Solution": "Check parameters and product status"
  },
  {
    "Error Code": "53406",
    "Error Description": "Please enable e-commerce capabilities first",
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
