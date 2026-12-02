# Query Custom Menu Information

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getCurrentSelfmenuInfo

This API provides the configuration of the custom menu currently used by the Official Account. If the menu was set via API calls, it returns the development configuration; if the menu was published via the Official Platform website, it returns the operational configuration set by the operator.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/cgi-bin/get_current_selfmenu_info?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.menu.getSelfMenu

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 1, 3, 15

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

None

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "is_menu_open",
    "Type": "number",
    "Example": "0",
    "Description": "Whether the menu is enabled. 0 represents disabled, 1 represents enabled.",
    "Enum": "0\n1"
  },
  {
    "Parameter": "selfmenu_info",
    "Type": "object",
    "Example": "-",
    "Description": "Menu information",
    "Enum": "-"
  }
]
```

### Res.selfmenu_info `Object Payload`

Menu information

```json
[
  {
    "Parameter": "button",
    "Type": "objarray",
    "Description": "Menu button"
  }
]
```

">

### Res.selfmenu_info.button(Array) `Object Payload`

Menu button

```json
[
  {
    "Parameter": "type",
    "Type": "string",
    "Example": "click",
    "Description": "The type of the menu button. For details, refer to the description of the Add Menu API."
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Example": "Today's Song",
    "Description": "Menu name"
  },
  {
    "Parameter": "value",
    "Type": "string",
    "Example": "-",
    "Description": "The meaning of the value varies depending on the menu type. For custom menus set on the official website: Text: text is saved to value; Img/voice: mediaID is saved to value; Video: video download link is saved to value; News: news article is saved to news_info, and mediaID is saved to value; View: link is saved to url. For custom menus set via API: click, scancode_push, scancode_waitmsg, pic_sysphoto, pic_photo_or_album, pic_weixin, location_select: value is saved to key; view: link is saved to url."
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Example": "-",
    "Description": "The meaning of the value varies depending on the menu type. For custom menus set on the official website: Text: text is saved to value; Img/voice: mediaID is saved to value; Video: video download link is saved to value; News: news article is saved to news_info, and mediaID is saved to value; View: link is saved to url. For custom menus set via API: click, scancode_push, scancode_waitmsg, pic_sysphoto, pic_photo_or_album, pic_weixin, location_select: value is saved to key; view: link is saved to url."
  },
  {
    "Parameter": "key",
    "Type": "string",
    "Example": "-",
    "Description": "The meaning of the value varies depending on the menu type. For custom menus set on the official website: Text: text is saved to value; Img/voice: mediaID is saved to value; Video: video download link is saved to value; News: news article is saved to news_info, and mediaID is saved to value; View: link is saved to url. For custom menus set via API: click, scancode_push, scancode_waitmsg, pic_sysphoto, pic_photo_or_album, pic_weixin, location_select: value is saved to key; view: link is saved to url."
  },
  {
    "Parameter": "news_info",
    "Type": "object",
    "Example": "-",
    "Description": "News article information"
  }
]
```

__news_info">

### Res.selfmenu_info.button(Array).news_info `Object Payload`

News article information

```json
[
  {
    "Parameter": "list",
    "Type": "objarray",
    "Description": "List of news articles"
  }
]
```

__news_info__list">

### Res.selfmenu_info.button(Array).news_info.list `Object Payload`

List of news articles

```json
[
  {
    "Parameter": "title",
    "Type": "string",
    "Description": "Title",
    "Enum": "-"
  },
  {
    "Parameter": "digest",
    "Type": "string",
    "Description": "Summary",
    "Enum": "-"
  },
  {
    "Parameter": "author",
    "Type": "string",
    "Description": "Author",
    "Enum": "-"
  },
  {
    "Parameter": "show_cover",
    "Type": "number",
    "Description": "Whether to display the cover. 0 means do not display, 1 means display.",
    "Enum": "0\n1"
  },
  {
    "Parameter": "cover_url",
    "Type": "string",
    "Description": "URL of the cover image",
    "Enum": "-"
  },
  {
    "Parameter": "content_url",
    "Type": "string",
    "Description": "URL of the body content",
    "Enum": "-"
  },
  {
    "Parameter": "source_url",
    "Type": "-",
    "Description": "URL of the original article. If left empty, the \"View Original\" entry will not be displayed.",
    "Enum": "-"
  }
]
```

## 4. Notes

1. Third-party platform developers can use this API to immediately check the custom menu configuration of an Official Account after the business is authorized to them, and then set up automatic reply rules via the API to improve the business experience of the Official Account operator.
2. The difference between this API and the custom menu query API is that the custom menu query API can only retrieve menus set via API, whereas this API can also retrieve menus set through the Official Platform website (mp.weixin.qq.com).
3. This API permission is available to verified/unverified Service Accounts/Official Accounts, as well as API test accounts.
4. From the perspective of the Official Account login authorization mechanism for third-party platforms, this API belongs to the "Messages and Menus" permission set.
5. The images/voice/video returned by this API are temporary materials (temporary materials are different each time they are retrieved, valid for 3 days, and can be retrieved via the "Material Management - Get Temporary Materials" API). The news articles (rich text messages) returned by this API are permanent materials (retrievable via the "Material Management - Get Permanent Materials" API).

## 5. Code Example

### 5.1 Example of menu set on the official website

Request Example

```json
{}
```

Response Example

```json
{
   "is_menu_open": 1,
   "selfmenu_info": {
       "button": [
           {
               "name": "button",
               "sub_button": {
                   "list": [
                       {
                           "type": "view",
                           "name": "view_url",
                           "url": "http://www.qq.com"
                       },
                       {
                           "type": "news",
                           "name": "news",
                           "value":"KQb_w_Tiz-nSdVLoTV35Psmty8hGBulGhEdbb9SKs-o",
                           "news_info": {
                               "list": [
                                   {
                                       "title": "MULTI_NEWS",
                                       "author": "JIMZHENG",
                                       "digest": "text",
                                       "show_cover": 0,
                                       "cover_url": "http://mmbiz.qpic.cn/mmbiz/GE7et87vE9vicuCibqXsX9GPPLuEtBfXfK0HKuBIa1A1cypS0uY1wickv70iaY1gf3I1DTszuJoS3lAVLvhTcm9sDA/0",
                                       "content_url": "http://mp.weixin.qq.com/s?__biz=MjM5ODUwNTM3Ng==&mid=204013432&idx=1&sn=80ce6d9abcb832237bf86c87e50fda15#rd",
                                       "source_url": ""
                                   },
                                   {
                                       "title": "MULTI_NEWS1",
                                       "author": "JIMZHENG",
                                       "digest": "MULTI_NEWS1",
                                       "show_cover": 1,
                                       "cover_url": "http://mmbiz.qpic.cn/mmbiz/GE7et87vE9vicuCibqXsX9GPPLuEtBfXfKnmnpXYgWmQD5gXUrEApIYBCgvh2yHsu3ic3anDUGtUCHwjiaEC5bicd7A/0",
                                       "content_url": "http://mp.weixin.qq.com/s?__biz=MjM5ODUwNTM3Ng==&mid=204013432&idx=2&sn=8226843afb14ecdecb08d9ce46bc1d37#rd",
                                       "source_url": ""
                                   }
                               ]
                           }
                       },
                       {
                           "type": "video",
                           "name": "video",
                           "value": "http://61.182.130.30/vweixinp.tc.qq.com/1007_114bcede9a2244eeb5ab7f76d951df5f.f10.mp4?vkey=77A42D0C2015FBB0A3653D29C571B5F4BBF1D243FBEF17F09C24FF1F2F22E30881BD350E360BC53F&sha=0&save=1"
                       },
                       {
                           "type": "voice",
                           "name": "voice",
                           "value": "nTXe3aghlQ4XYHa0AQPWiQQbFW9RVtaYTLPC1PCQx11qc9UB6CiUPFjdkeEtJicn"
                       }
                   ]
               }
           },
           {
               "type": "text",
               "name": "text",
               "value": "This is text!"
           },
           {
               "type": "img",
               "name": "photo",
               "value": "ax5Whs5dsoomJLEppAvftBUuH7CgXCZGFbFJifmbUjnQk_ierMHY99Y5d2Cv14RD"
           }
       ]
   }
}
```

### 5.2 Example of menu set via API

Request Example

``` json
{}
```

Response Example

```json
{
   "is_menu_open": 1,
   "selfmenu_info": {
       "button": [
           {
               "type": "click",
               "name": "Today's Song",
               "key": "V1001_TODAY_MUSIC"
           },
           {
               "name": "Menu",
               "sub_button": {
                   "list": [
                       {
                           "type": "view",
                           "name": "Search",
                           "url": "http://www.soso.com/"
                       },
                       {
                           "type": "view",
                           "name": "Video",
                           "url": "http://v.qq.com/"
                       },
                       {
                           "type": "click",
                           "name": "Like Us",
                           "key": "V1001_GOOD"
                       }
                   ]
               }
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
    "Solution": "System is busy. Please try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or is not the latest one retrieved. Please verify the validity of the access_token."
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
