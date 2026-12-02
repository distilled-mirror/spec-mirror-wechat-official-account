# Upload image and text message material

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: uploadnewsmsg

This API is used to upload image and text messages. This capability has been updated to [Draft Box](/doc/service/api/draftbox/draftmanage/api_draft_add.en.md).

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/media/uploadnews?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 1, 7-9, 11, 100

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
    "Description": "Image and text message. One image and text message supports 1 to 8 articles."
  }
]
```

">

### Body.articles(Array) `Object Payload`

Image and text message. One image and text message supports 1 to 8 articles.

```json
[
  {
    "Parameter": "title",
    "Type": "string",
    "Required": "Yes",
    "Description": "Title of the image and text message."
  },
  {
    "Parameter": "author",
    "Type": "string",
    "Required": "No",
    "Description": "Author of the image and text message."
  },
  {
    "Parameter": "thumb_media_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "The \u0000INLINECODE_3\u0000 of the thumbnail for the image and text message. You can obtain it in Material Management - Add Temporary Material."
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Required": "Yes",
    "Description": "Content of the image and text message page. HTML tags are supported. Official Accounts with WeChat Pay permissions can use the \u0000INLINECODE_4\u0000 tag; other Official Accounts cannot."
  },
  {
    "Parameter": "content_source_url",
    "Type": "string",
    "Required": "No",
    "Description": "The page displayed when clicking \"Read Original\" on the image and text message page. Due to security restrictions, to jump to the App Store, you can use the short link services of itun.es or appsto.re and append the \u0000INLINECODE_5\u0000 suffix to the short link."
  },
  {
    "Parameter": "digest",
    "Type": "string",
    "Required": "No",
    "Description": "Description of the image and text message. If this field is empty, the first 64 characters of the main text will be captured by default."
  },
  {
    "Parameter": "show_cover_pic",
    "Type": "number",
    "Required": "No",
    "Description": "Whether to display the cover. 1 means display, 0 means do not display."
  },
  {
    "Parameter": "need_open_comment",
    "Type": "number",
    "Required": "No",
    "Description": "Whether to enable comments. 0 means disable, 1 means enable."
  },
  {
    "Parameter": "only_fans_can_comment",
    "Type": "-",
    "Required": "No",
    "Description": "Whether only followers can comment. 0 means everyone can comment, 1 means only followers can comment."
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "type",
    "Type": "string",
    "Description": "Media file type. Image and text message (\u0000INLINECODE_7\u0000)."
  },
  {
    "Parameter": "media_id",
    "Type": "string",
    "Description": "The unique identifier obtained after uploading the image and text message."
  },
  {
    "Parameter": "created_at",
    "Type": "string",
    "Description": "Media file upload time."
  }
]
```

## 4. Notes

If you need to insert a Mini Program into a mass-sent image and text message, you must add the Mini Program jump link in the `content` field when calling the upload image and text message material API. The following three styles are available:

 Mini Program card jump to Mini Program, code example:
```
<mp-common-miniprogram data-miniprogram-appid="wx123123123" data-miniprogram-path="pages/index/index" data-miniprogram-title=" Mini Program sample" data-miniprogram-imageurl="http://example.com/demo.jpg" data-miniprogram-type="card"></mp-common-miniprogram>
```
Text jump to Mini Program, code example:
```
<p><a data-miniprogram-appid="wx123123123" data-miniprogram-path="pages/index" href="">Click text to jump to Mini Program </a></p>
```
Image jump to Mini Program, code example:
```
<p><a data-miniprogram-appid="wx123123123" data-miniprogram-path="pages/index" href=""><img src="https://mmbiz.qpic.cn/mmbiz_jpg/demo/0?wx_fmt=jpg" alt="" data-width="null" data-ratio="NaN"></a></p>
```

## 5. Code Example

Request Example

``` json
{
   "articles": [	 
        {
            "thumb_media_id":"qI6_Ze_6PtV7svjolgs-rN6stStuHIjs9_DidOHaj0Q-mwvBelOXCFZiq2OsIU-p",
            "author":"xxx",		
            "title":"Happy Day",		 
            "content_source_url":"www.qq.com",		
            "content":"content",		 
            "digest":"digest",
            "show_cover_pic":1,
            "need_open_comment":1,
            "only_fans_can_comment":1
        },	 
        {
            "thumb_media_id":"qI6_Ze_6PtV7svjolgs-rN6stStuHIjs9_DidOHaj0Q-mwvBelOXCFZiq2OsIU-p",
            "author":"xxx",		
            "title":"Happy Day",		 
            "content_source_url":"www.qq.com",		
            "content":"content",		 
            "digest":"digest",
            "show_cover_pic":0,
            "need_open_comment":1,
            "only_fans_can_comment":1
        }
   ]
}
```

Response Example

``` json
{
   "type":"news",
   "media_id":"CsEf3ldqkAYJAU6EJeIkStVDSvffUJ54vqbThMgplD-VJXXof6ctX5fI6-aYyUiQ",
   "created_at":1391857799
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "ok or in a normal state",
    "Solution": "ok means transitioning from an abnormal state to a normal state. in a normal state means it was originally in a normal state.\nEND"
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "Certified Only",
    "Service Account": "Certified Only"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
