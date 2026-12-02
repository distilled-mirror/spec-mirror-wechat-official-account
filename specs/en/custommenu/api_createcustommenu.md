# Create a Custom Menu

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: createCustomMenu

This interface is used to create a custom menu for an Official Account or Service Account.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/menu/create?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.menu.create

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 15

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
    "Parameter": "button",
    "Type": "objarray",
    "Required": "Yes",
    "Description": "Array of first-level menu structs"
  }
]
```

">

### Body.button(Array) `Object Payload`

Array of first-level menu structs

```json
[
  {
    "Parameter": "type",
    "Type": "string",
    "Required": "No",
    "Example": "click",
    "Description": "Menu response action type (mutually exclusive with \u0000INLINECODE_3\u0000)",
    "Enum": "Enum Values"
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Required": "Yes",
    "Example": "Today's Song",
    "Description": "Menu title, not exceeding 16 bytes; sub-menu titles not exceeding 60 bytes",
    "Enum": "-"
  },
  {
    "Parameter": "key",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Menu KEY value, used for Message API pushes, not exceeding 128 bytes. Required for \u0000INLINECODE_4\u0000 and other click types.",
    "Enum": "-"
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Web link, which can be opened when the user clicks the menu, not exceeding 1024 bytes. If the type is \u0000INLINECODE_5\u0000, older versions of clients that do not support Mini Program will open this URL. Required for \u0000INLINECODE_6\u0000 and \u0000INLINECODE_7\u0000 types.",
    "Enum": "-"
  },
  {
    "Parameter": "media_id",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_8\u0000 returned by the Add Permanent Material interface. Required for \u0000INLINECODE_9\u0000 and \u0000INLINECODE_10\u0000 types.",
    "Enum": "-"
  },
  {
    "Parameter": "appid",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Mini Program AppID (configurable only for certified accounts). Required for \u0000INLINECODE_11\u0000 type. Note that \u0000INLINECODE_12\u0000 must be lowercase.",
    "Enum": "-"
  },
  {
    "Parameter": "pagepath",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Mini Program page path. Required for \u0000INLINECODE_13\u0000 type.",
    "Enum": "-"
  },
  {
    "Parameter": "article_id",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_14\u0000 obtained after publishing. Required for \u0000INLINECODE_15\u0000 and \u0000INLINECODE_16\u0000 types.",
    "Enum": "-"
  },
  {
    "Parameter": "sub_button",
    "Type": "objarray",
    "Required": "No",
    "Example": "-",
    "Description": "Array of second-level menu structs",
    "Enum": "-"
  }
]
```

__sub_button">

### Body.button(Array).sub_button `Object Payload`

Array of second-level menu structs

```json
[
  {
    "Parameter": "type",
    "Type": "string",
    "Required": "Yes",
    "Example": "click",
    "Description": "Menu response action type (same as first-level menu \u0000INLINECODE_18\u0000)"
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Required": "Yes",
    "Example": "Today's Song",
    "Description": "Menu title, not exceeding 16 bytes; sub-menu titles not exceeding 60 bytes"
  },
  {
    "Parameter": "key",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Menu KEY value, used for Message API pushes, not exceeding 128 bytes. Required for \u0000INLINECODE_19\u0000 and other click types."
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Web link, which can be opened when the user clicks the menu, not exceeding 1024 bytes. If the type is \u0000INLINECODE_20\u0000, older versions of clients that do not support Mini Program will open this URL. Required for \u0000INLINECODE_21\u0000 and \u0000INLINECODE_22\u0000 types."
  },
  {
    "Parameter": "media_id",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_23\u0000 returned by the Add Permanent Material interface. Required for \u0000INLINECODE_24\u0000 and \u0000INLINECODE_25\u0000 types."
  },
  {
    "Parameter": "appid",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Mini Program AppID (configurable only for certified Official Accounts). Required for \u0000INLINECODE_26\u0000 type."
  },
  {
    "Parameter": "pagepath",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Mini Program page path. Required for \u0000INLINECODE_27\u0000 type."
  },
  {
    "Parameter": "article_id",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_28\u0000 obtained after publishing. Required for \u0000INLINECODE_29\u0000 and \u0000INLINECODE_30\u0000 types."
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
    "Description": "Error Description"
  }
]
```

## 4. Enum Information

__type">

### Body.button(Array).type `Enum`

Menu response action type (mutually exclusive with `sub_button`)

```json
[
  {
    "Enum Value": "click",
    "Description": "click"
  },
  {
    "Enum Value": "view",
    "Description": "view"
  },
  {
    "Enum Value": "scancode_push",
    "Description": "scancode_push"
  },
  {
    "Enum Value": "scancode_waitmsg",
    "Description": "scancode_waitmsg"
  },
  {
    "Enum Value": "pic_sysphoto",
    "Description": "pic_sysphoto"
  },
  {
    "Enum Value": "pic_photo_or_album",
    "Description": "pic_photo_or_album"
  },
  {
    "Enum Value": "pic_weixin",
    "Description": "pic_weixin"
  },
  {
    "Enum Value": "location_select",
    "Description": "location_select"
  },
  {
    "Enum Value": "media_id",
    "Description": "media_id"
  },
  {
    "Enum Value": "article_id",
    "Description": "article_id"
  },
  {
    "Enum Value": "article_view_limited",
    "Description": "article_view_limited"
  },
  {
    "Enum Value": "miniprogram",
    "Description": "miniprogram"
  }
]
```

## 5. Notes

1. A custom menu can contain at most three first-level menus, and each first-level menu can contain at most five second-level menus.
2. First-level menu names are limited to 4 Chinese characters, and second-level menu names to 8 Chinese characters. Excess characters will be replaced with "..."
3. After creating a custom menu, the menu refresh strategy is as follows: when a user enters the session page or profile page of the Official Account/Service Account, if the last menu fetch request was more than 5 minutes ago, the menu will be fetched. If there are updates, the client menu will be refreshed. To test, you can try unfollowing and then re-following the Official Account/Service Account to see the effect after creation.

The custom menu interface supports various button types, as follows:
1. click: Pushes an event upon click. After a user clicks a `click` type button, the WeChat server will push a message of type `event` to the developer via the Message API (refer to the Message API Guide), including the `key` value filled in by the developer. The developer can interact with the user via this custom `key` value.
2. view: Redirects to a URL. After a user clicks a `view` type button, the WeChat client will open the web URL filled in by the developer. This can be combined with the Web Authorization API to obtain user basic information.
3. scancode_push: Pushes a scan event. After a user clicks the button, the WeChat client will launch the "Scan" tool. After the scan is completed, the scan result is displayed (if it is a URL, the user will be directed to the URL), and the scan result is sent to the developer. The developer can then send a message.
4. scancode_waitmsg: Pushes a scan event and displays a "Message Receiving" prompt. After a user clicks the button, the WeChat client will launch the "Scan" tool. After the scan is completed, the scan result is sent to the developer, the scan tool is closed, and a "Message Receiving" prompt is displayed. The developer may then send a message.
5. pic_sysphoto: Launches the system camera. After a user clicks the button, the WeChat client will launch the system camera. After taking a photo, the photo is sent to the developer, and an event is pushed. The system camera is then closed. The developer may then send a message.
6. pic_photo_or_album: Launches a selector for photo or album. After a user clicks the button, the WeChat client will display a selector for the user to choose between "Take Photo" or "Select from Album". After selection, it follows the other two flows.
7. pic_weixin: Launches the WeChat album. After a user clicks the button, the WeChat client will launch the WeChat album. After selection, the selected photos are sent to the developer's server, and an event is pushed. The album is then closed. The developer may then send a message.
8. location_select: Launches the location selector. After a user clicks the button, the WeChat client will launch the location selection tool. After selection, the selected location is sent to the developer's server, and the location selection tool is closed. The developer may then send a message.
9. media_id: Sends a message (other than text). After a user clicks a `media_id` type button, the WeChat server will send the media corresponding to the permanent media ID filled in by the developer to the user. The permanent media type can be images, audio, or video. Note: The permanent media ID must be a valid ID obtained after uploading via the "Material Management/Add Permanent Material" interface.
10. article_id: After a user clicks an `article_id` type button, the WeChat client will send the graphic message filled in by the developer as a card.
11. article_view_limited: Similar to `view_limited`, but uses `article_id` instead of `media_id`.

Note: After the draft interface grayscale release is completed, `media_id` and `view_limited` for graphic message types will no longer be supported. If needed, please use `article_id` and `article_view_limited` instead.

**Please note that events 3 to 8 are only supported by WeChat iPhone version 5.4.1 and above, and WeChat Android version 5.4 and above. Older versions of WeChat will not respond to clicks, and developers will not receive event pushes. Types 9-11 are event types specifically prepared for Official Accounts under third-party platforms that are not WeChat Certified (specifically, those that have not passed qualification certification). They do not have event pushes and have relatively limited capabilities. Other types of Official Accounts/Service Accounts do not need to use them.**

## 6. Code Example

### 6.1 `click` and `view`

Request Example

```json
 {
     "button":[
     {
          "type":"click",
          "name":"Today's Song",
          "key":"V1001_TODAY_MUSIC"
      },
      {
           "name":"Menu",
           "sub_button":[
           {
               "type":"view",
               "name":"Search",
               "url":"http://www.soso.com/"
            },
            {
                 "type":"miniprogram",
                 "name":"wxa",
                 "url":"http://mp.weixin.qq.com",
                 "appid":"wx286b93c14bbf93aa",
                 "pagepath":"pages/lunar/index"
             },
            {
               "type":"click",
               "name":"Give us a like",
               "key":"V1001_GOOD"
            }]
       }]
 }
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

### 6.2 Other New Button Types

Request Example

```json
{
    "button": [
        {
            "name": "Scan QR Code",
            "sub_button": [
                {
                    "type": "scancode_waitmsg",
                    "name": "Scan with Prompt",
                    "key": "rselfmenu_0_0",
                    "sub_button": [ ]
                },
                {
                    "type": "scancode_push",
                    "name": "Scan and Push Event",
                    "key": "rselfmenu_0_1",
                    "sub_button": [ ]
                }
            ]
        },
        {
            "name": "Send Image",
            "sub_button": [
                {
                    "type": "pic_sysphoto",
                    "name": "Take Photo from System",
                    "key": "rselfmenu_1_0",
                   "sub_button": [ ]
                 },
                {
                    "type": "pic_photo_or_album",
                    "name": "Take Photo or Select from Album",
                    "key": "rselfmenu_1_1",
                    "sub_button": [ ]
                },
                {
                    "type": "pic_weixin",
                    "name": "Select from WeChat Album",
                    "key": "rselfmenu_1_2",
                    "sub_button": [ ]
                }
            ]
        },
        {
            "name": "Send Location",
            "type": "location_select",
            "key": "rselfmenu_2_0"
        },
        {
           "type": "media_id",
           "name": "Image",
           "media_id": "MEDIA_ID1"
        },
        {
           "type": "view_limited",
           "name": "Article Message",
           "media_id": "MEDIA_ID2"
        },
        {
            "type": "article_id",
            "name": "Published Article Message",
            "article_id": "ARTICLE_ID1"
        },
        {
            "type": "article_view_limited",
            "name": "Published Article Message",
            "article_id": "ARTICLE_ID2"
        }
    ]
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

## 7. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "ok or in a normal state",
    "Solution": "\"ok\" refers to a state transitioning from abnormal to normal, while \"in a normal state\" refers to a state that was already normal."
  },
  {
    "Error Code": "40018",
    "Error Description": "invalid button name size",
    "Solution": "Invalid button name length"
  }
]
```

## 8. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "Certified Only",
    "Service Account": "✔"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
