# Send Customer Service Message

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: sendCustomMessage

This API is used to send customer service messages of various types, primarily applicable to scenarios involving manual message processing.

When a user interacts with an application through specific actions, WeChat pushes the message data to the developer. The developer can then call the Customer Service API within a specific time frame (currently 48 hours) to send a message to the regular user by POSTing a JSON data package.

The currently allowed actions are as follows (the Official Accounts Platform may update this list based on operational conditions; different actions trigger different permissions for the Customer Service API):

1. User sends a message
2. Clicks a custom menu item (Only three menu types trigger the Customer Service API: click-push event, scan-QR-code-push event, and scan-QR-code-push event with "Message Receiving" prompt box)
3. Follows the Official Account
4. Scans a QR code

Customer service message delivery rules for each scenario:
|Scenario | Delivery Quota | Quota Validity|
|---|---|---|
|User sends a message| 5 messages |48 hours|
|Clicks a custom menu item| 3 messages| 1 minute|
|Follows the Official Account|3 messages| 1 minute|
|Scans a QR code| 3 messages| 1 minute|

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/message/custom/send?access_token=ACCESS_TOKEN
```

> **Encryption Support:** This API supports secondary encryption and signature for service communication, which can effectively prevent data tampering and leakage. [View Details](/miniprogram/dev/server/getting_started/api_signature.en.md)

### Cloud Call

- Call Method: customerServiceMessage.send

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 1, 6, 19, 100-101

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
    "Parameter": "touser",
    "Type": "string",
    "Required": "Yes",
    "Description": "The user's OpenID"
  },
  {
    "Parameter": "msgtype",
    "Type": "string",
    "Required": "Yes",
    "Description": "Message type. \u0000INLINECODE_2\u0000 indicates a text message; \u0000INLINECODE_3\u0000 indicates an image message; \u0000INLINECODE_4\u0000 indicates a rich media link; \u0000INLINECODE_5\u0000 indicates a Mini Program card."
  },
  {
    "Parameter": "text",
    "Type": "object",
    "Required": "No",
    "Description": "Text message. Required when \u0000INLINECODE_6\u0000."
  },
  {
    "Parameter": "image",
    "Type": "object",
    "Required": "No",
    "Description": "Image message. Required when \u0000INLINECODE_7\u0000."
  },
  {
    "Parameter": "voice",
    "Type": "object",
    "Required": "No",
    "Description": "Voice message. Required when \u0000INLINECODE_8\u0000."
  },
  {
    "Parameter": "video",
    "Type": "object",
    "Required": "No",
    "Description": "Video message. Required when \u0000INLINECODE_9\u0000."
  },
  {
    "Parameter": "music",
    "Type": "object",
    "Required": "No",
    "Description": "Music message. Required when \u0000INLINECODE_10\u0000."
  },
  {
    "Parameter": "news",
    "Type": "object",
    "Required": "No",
    "Description": "Rich media message (click to navigate to an external link). Required when \u0000INLINECODE_11\u0000."
  },
  {
    "Parameter": "mpnews",
    "Type": "object",
    "Required": "No",
    "Description": "Rich media message (click to navigate to a rich media article page). Required when \u0000INLINECODE_12\u0000. The number of rich media articles is limited to 1. Note: If the number of articles exceeds 1, error code 45008 will be returned. (After the gray-scale release of drafts is completed, this type will no longer be supported.)"
  },
  {
    "Parameter": "mpnewsarticle",
    "Type": "object",
    "Required": "No",
    "Description": "Rich media message (click to navigate to a rich media article page). Required when \u0000INLINECODE_13\u0000. Use the \u0000INLINECODE_14\u0000 obtained via the \"Publish\" series of APIs."
  },
  {
    "Parameter": "msgmenu",
    "Type": "object",
    "Required": "No",
    "Description": "Menu message. Required when \u0000INLINECODE_15\u0000."
  },
  {
    "Parameter": "wxcard",
    "Type": "object",
    "Required": "No",
    "Description": "Card/voucher information. Required when \u0000INLINECODE_16\u0000."
  },
  {
    "Parameter": "miniprogrampage",
    "Type": "object",
    "Required": "No",
    "Description": "Mini Program message. Required when \u0000INLINECODE_17\u0000."
  },
  {
    "Parameter": "customservice",
    "Type": "object",
    "Required": "No",
    "Description": "Send the message on behalf of a specific customer service account."
  },
  {
    "Parameter": "aimsgcontext",
    "Type": "object",
    "Required": "No",
    "Description": "AI message context"
  },
  {
    "Parameter": "businessid",
    "Type": "string",
    "Required": "No",
    "Description": "Sub Merchant ID. Not required for regular accounts."
  }
]
```

### Body.text `Object Payload`

Text message. Required when `msgtype="text"`.

```json
[
  {
    "Parameter": "content",
    "Type": "string",
    "Required": "Yes",
    "Description": "Text content. Supports inserting text links to navigate to a Mini Program.\n\nExample: \u0000INLINECODE_20\u0000\n\nNotes:\n1. For the \u0000INLINECODE_21\u0000 field, enter the Mini Program appid to indicate that the link navigates to the Mini Program;\n2. For the \u0000INLINECODE_22\u0000 field, enter the Mini Program path. The path must match the one in \u0000INLINECODE_23\u0000 and can include parameters;\n3. For client versions that do not support the \u0000INLINECODE_24\u0000 field, if an \u0000INLINECODE_25\u0000 field is present, the navigation will still go to the web link specified in \u0000INLINECODE_26\u0000;\n4. The Mini Program corresponding to \u0000INLINECODE_27\u0000 must be bound to the Official Account."
  }
]
```

### Body.image `Object Payload`

Image message. Required when `msgtype="image"`.

```json
[
  {
    "Parameter": "media_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Media ID, obtained via the Material Upload API."
  }
]
```

### Body.voice `Object Payload`

Voice message. Required when `msgtype="voice"`.

```json
[
  {
    "Parameter": "media_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Media ID, obtained via the Material Upload API."
  }
]
```

### Body.video `Object Payload`

Video message. Required when `msgtype="video"`.

```json
[
  {
    "Parameter": "media_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Media ID, obtained via the Material Upload API."
  },
  {
    "Parameter": "thumb_media_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Thumbnail media ID, obtained via the Material Upload API."
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Required": "No",
    "Description": "Video title"
  },
  {
    "Parameter": "description",
    "Type": "string",
    "Required": "No",
    "Description": "Video description"
  }
]
```

### Body.music `Object Payload`

Music message. Required when `msgtype="music"`.

```json
[
  {
    "Parameter": "title",
    "Type": "string",
    "Required": "Yes",
    "Description": "Music title"
  },
  {
    "Parameter": "description",
    "Type": "string",
    "Required": "Yes",
    "Description": "Music description"
  },
  {
    "Parameter": "musicurl",
    "Type": "string",
    "Required": "Yes",
    "Description": "Music link"
  },
  {
    "Parameter": "hqmusicurl",
    "Type": "string",
    "Required": "No",
    "Description": "High-quality music link"
  },
  {
    "Parameter": "thumb_media_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Thumbnail media ID"
  }
]
```

### Body.news `Object Payload`

Rich media message (click to navigate to an external link). Required when `msgtype="news"`.

```json
[
  {
    "Parameter": "articles",
    "Type": "objarray",
    "Required": "Yes",
    "Description": "The number of rich media articles is limited to 1."
  }
]
```

### Body.mpnews `Object Payload`

Rich media message (click to navigate to a rich media article page). Required when `msgtype="mpnews"`. The number of rich media articles is limited to 1. Note: If the number of articles exceeds 1, error code 45008 will be returned. (After the gray-scale release of drafts is completed, this type will no longer be supported.)

```json
[
  {
    "Parameter": "media_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Material ID, obtained via the Material Upload API."
  }
]
```

### Body.mpnewsarticle `Object Payload`

Rich media message (click to navigate to a rich media article page). Required when `msgtype="mpnewsarticle"`. Use the `article_id` obtained via the "Publish" series of APIs.

```json
[
  {
    "Parameter": "article_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Published article ID"
  }
]
```

### Body.msgmenu `Object Payload`

Menu message. Required when `msgtype="msgmenu"`.

```json
[
  {
    "Parameter": "head_content",
    "Type": "string",
    "Required": "No",
    "Description": "Menu description"
  },
  {
    "Parameter": "list",
    "Type": "objarray",
    "Required": "Yes",
    "Description": "Menu content"
  },
  {
    "Parameter": "tail_content",
    "Type": "string",
    "Required": "No",
    "Description": "Menu ending"
  }
]
```

### Body.wxcard `Object Payload`

Card/voucher information. Required when `msgtype="wxcard"`.

```json
[
  {
    "Parameter": "card_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Card/Voucher ID"
  }
]
```

### Body.miniprogrampage `Object Payload`

Mini Program message. Required when `msgtype="miniprogrampage"`.

```json
[
  {
    "Parameter": "title",
    "Type": "string",
    "Required": "Yes",
    "Description": "Mini Program card title"
  },
  {
    "Parameter": "appid",
    "Type": "string",
    "Required": "Yes",
    "Description": "Mini Program AppID"
  },
  {
    "Parameter": "pagepath",
    "Type": "string",
    "Required": "Yes",
    "Description": "Page path of the Mini Program, aligned with \u0000INLINECODE_49\u0000. Supports parameters, e.g., \u0000INLINECODE_50\u0000"
  },
  {
    "Parameter": "thumb_media_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Cover image for the Mini Program message card. \u0000INLINECODE_51\u0000 type \u0000INLINECODE_52\u0000, obtained by uploading an image file via the Material Upload API. Recommended size: 520x416"
  }
]
```

### Body.customservice `Object Payload`

Send the message on behalf of a specific customer service account.

```json
[
  {
    "Parameter": "kf_account",
    "Type": "string",
    "Required": "Yes",
    "Description": "Customer service account"
  }
]
```

### Body.aimsgcontext `Object Payload`

AI message context

```json
[
  {
    "Parameter": "is_ai_msg",
    "Type": "number",
    "Required": "No",
    "Description": "Add gray-colored wording \"Content generated by third-party AI\" below the message. 0: Do not add; 1: Add."
  }
]
```

">

### Body.news.articles(Array) `Object Payload`

The number of rich media articles is limited to 1.

```json
[
  {
    "Parameter": "title",
    "Type": "string",
    "Required": "Yes",
    "Description": "Message title"
  },
  {
    "Parameter": "description",
    "Type": "string",
    "Required": "Yes",
    "Description": "Message description"
  },
  {
    "Parameter": "picurl",
    "Type": "string",
    "Required": "Yes",
    "Description": "Cover image URL"
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Required": "Yes",
    "Description": "Navigation URL"
  }
]
```

">

### Body.msgmenu.list(Array) `Object Payload`

Menu content

```json
[
  {
    "Parameter": "id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Menu value"
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Required": "Yes",
    "Description": "Menu item"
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
    "Description": "Error description"
  }
]
```

## 4. Notes

- When sending text messages, you can add clickable text links to navigate to a Mini Program.
- For the `data-miniprogram-appid` field, enter the Mini Program appid to indicate that the link navigates to the Mini Program.
- For the `data-miniprogram-path` field, enter the Mini Program path. The path must match the one in `app.json` and can include parameters.
- For client versions that do not support the `data-miniprogram-appid` field (versions below 6.5.16), if an `href` field is present, the navigation will still go to the link specified in `href`.
- To send a text message containing a text link to a Mini Program, the `data-miniprogram-appid` must be the appid of that Mini Program.

## 5. Code Example

### 5.1 Send Text Message

Request Example

``` json
{
 "touser":"OPENID",
 "msgtype":"text",
 "text":
 {
 "content":`Text content <a href="http://www.qq.com" data-miniprogram-appid="appid" data-miniprogram-path="pages/index/index">Click to navigate to Mini Program </a>`
},
 "customservice":{
 "kf_account": "test1@kftest"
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

### 5.2 Send Image Message

Request Example

``` json
{
    "touser":"OPENID",
    "msgtype":"image",
    "image":
    {
      "media_id":"MEDIA_ID"
    }
}
````

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

### 5.3 Send Voice Message

Request Example

``` json
{
    "touser":"OPENID",
    "msgtype":"voice",
    "voice":
    {
      "media_id":"MEDIA_ID"
    }
}
````

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

### 5.4 Send Video Message

Request Example

``` json
{
    "touser":"OPENID",
    "msgtype":"video",
    "video":
    {
      "media_id":"MEDIA_ID",
      "thumb_media_id":"MEDIA_ID",
      "title":"TITLE",
      "description":"DESCRIPTION"
    }
}
````

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

### 5.5 Send Music Message

Request Example

``` json
{
    "touser":"OPENID",
    "msgtype":"music",
    "music":
    {
      "title":"MUSIC_TITLE",
      "description":"MUSIC_DESCRIPTION",
      "musicurl":"MUSIC_URL",
      "hqmusicurl":"HQ_MUSIC_URL",
      "thumb_media_id":"THUMB_MEDIA_ID" 
    }
}
````

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

### 5.6 Send External Link Rich Media Message

Request Example

``` json
{
    "touser":"OPENID",
    "msgtype":"news",
    "news":{
        "articles": [
         {
             "title":"Happy Day",
             "description":"Is Really A Happy Day",
             "url":"URL",
             "picurl":"PIC_URL"
         }
         ]
    }
}
````

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

### 5.7 Send Official Account Rich Media Message (Deprecated)

Request Example

``` json
{
    "touser":"OPENID",
    "msgtype":"mpnews",
    "mpnews":
    {
         "media_id":"MEDIA_ID"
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

### 5.8 Send Official Account Rich Media Message

Request Example

``` json
{
    "touser":"OPENID",
    "msgtype":"mpnewsarticle",
    "mpnewsarticle": {
         "article_id":"ARTICLE_ID"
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

### 5.9 Send Menu Message

Request Example

``` json
{
  "touser": "OPENID",
  "msgtype": "msgmenu",
  "msgmenu": {
    "head_content": "Are you satisfied with this service? ",
    "list": [
      {
        "id": "101",
        "content": "Satisfied"
      },
      {
        "id": "102",
        "content": "Not Satisfied"
      }
    ],
    "tail_content": "Welcome back"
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

### 5.10 Send Card/Voucher Message

Request Example

``` json
{
  "touser":"OPENID", 
  "msgtype":"wxcard",
  "wxcard":
  {              
   "card_id":"123dsdajkasd231jhksad"        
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

### 5.11 Send Mini Program Message

Request Example

``` json
{
    "touser":"OPENID",
    "msgtype":"miniprogrampage",
    "miniprogrampage":
    {
        "title":"title",
        "appid":"appid",
        "pagepath":"pagepath",
        "thumb_media_id":"thumb_media_id"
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
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System busy. Please ask the developer to wait and try again."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Incorrect AppSecret when obtaining access_token, or invalid access_token. The developer should carefully verify the correctness of the AppSecret or check if the API is being called for the correct Official Account."
  },
  {
    "Error Code": "40013",
    "Error Description": "invalid appid",
    "Solution": "Invalid AppID. The developer should check the correctness of the AppID, avoid abnormal characters, and note the case sensitivity."
  },
  {
    "Error Code": "70000",
    "Error Description": "To protect the rights of minors, the sending of this message failed.",
    "Solution": ""
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "✔",
    "Official Account": "Certified Only",
    "Service Account": "Certified Only",
    "Mini Game": "✔"
  }
]
```

- ✔：This account type can call this API。
- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
