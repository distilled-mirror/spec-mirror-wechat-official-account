# Preview Message

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: preview

This API sends a message to a specified user to display the message style and layout on mobile devices.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/message/mass/preview?access_token=ACCESS_TOKEN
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
    "Parameter": "touser",
    "Type": "string",
    "Required": "No",
    "Description": "The OpenID of the user receiving the message, corresponding to the official account (choose either touser or towxname)."
  },
  {
    "Parameter": "towxname",
    "Type": "string",
    "Required": "No",
    "Description": "The WeChat ID of the user receiving the message, used for previewing by WeChat ID (choose either touser or towxname)."
  },
  {
    "Parameter": "msgtype",
    "Type": "string",
    "Required": "Yes",
    "Description": "The type of the mass-sent message: mpnews for articles, text for text messages, voice for voice messages, music for music messages, image for image stickers, mpvideo for videos, and wxcard for cards/coupons."
  },
  {
    "Parameter": "mpnews",
    "Type": "object",
    "Required": "No",
    "Description": "Article"
  },
  {
    "Parameter": "text",
    "Type": "object",
    "Required": "No",
    "Description": "Text Message"
  },
  {
    "Parameter": "voice",
    "Type": "object",
    "Required": "No",
    "Description": "Voice Message"
  },
  {
    "Parameter": "music",
    "Type": "object",
    "Required": "No",
    "Description": "Music Message"
  },
  {
    "Parameter": "image",
    "Type": "object",
    "Required": "No",
    "Description": "Image Sticker Message"
  },
  {
    "Parameter": "mpvideo",
    "Type": "object",
    "Required": "No",
    "Description": "Video Message"
  },
  {
    "Parameter": "wxcard",
    "Type": "object",
    "Required": "No",
    "Description": "Card/Coupon Message"
  }
]
```

### Body.mpnews `Object Payload`

Article

```json
[
  {
    "Parameter": "media_id",
    "Type": "-",
    "Required": "No",
    "Description": "The media_id of the message used for mass sending."
  }
]
```

### Body.text `Object Payload`

Text Message

```json
[
  {
    "Parameter": "content",
    "Type": "-",
    "Required": "No",
    "Description": "The content of the text when sending a text message."
  }
]
```

### Body.voice `Object Payload`

Voice Message

```json
[
  {
    "Parameter": "media_id",
    "Type": "-",
    "Required": "No",
    "Description": "The media_id of the message used for mass sending."
  }
]
```

### Body.music `Object Payload`

Music Message

```json
[
  {
    "Parameter": "media_id",
    "Type": "-",
    "Required": "No",
    "Description": "The media_id of the message used for mass sending."
  }
]
```

### Body.image `Object Payload`

Image Sticker Message

```json
[
  {
    "Parameter": "media_id",
    "Type": "-",
    "Required": "No",
    "Description": "The media_id of the message used for mass sending."
  }
]
```

### Body.mpvideo `Object Payload`

Video Message

```json
[
  {
    "Parameter": "media_id",
    "Type": "-",
    "Required": "No",
    "Description": "The media_id of the message used for mass sending."
  }
]
```

### Body.wxcard `Object Payload`

Card/Coupon Message

```json
[
  {
    "Parameter": "card_id",
    "Type": "string",
    "Required": "No",
    "Description": "Card/Coupon ID"
  },
  {
    "Parameter": "card_ext",
    "Type": "object",
    "Required": "No",
    "Description": "Card/Coupon Attributes"
  }
]
```

### Body.wxcard.card_ext `Object Payload`

Card/Coupon Attributes

```json
[
  {
    "Parameter": "code",
    "Type": "string",
    "Required": "No",
    "Description": "Card/Coupon Code"
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Required": "No",
    "Description": "User OpenID"
  },
  {
    "Parameter": "timestamp",
    "Type": "string",
    "Required": "No",
    "Description": "Timestamp"
  },
  {
    "Parameter": "signature",
    "Type": "string",
    "Required": "No",
    "Description": "Signature"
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
    "Description": "Error Code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error Message"
  }
]
```

## 4. Notes

To meet the needs of third-party platform developers, in addition to the existing preview capability by OpenID, the capability to send previews to specified WeChat IDs has been added. However, this capability is limited to 100 calls per day. Please do not abuse it.

## 5. Code Example

Request Example

``` json
{
   "towxname":"Example WeChat ID", 
   "mpnews":{              
      "media_id":"123dsdajkasd231jhksad"             
   },
   "msgtype":"mpnews" 
}
```

Response Example

``` json
{
   "errcode":0,
   "errmsg":"preview success"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "ok or in a normal state",
    "Solution": "ok refers to the state changing from abnormal to normal; in a normal state refers to the state being normal from the beginning."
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
