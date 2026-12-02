# Create a Personalized Menu

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: addConditionalMenu

To help Official Accounts achieve flexible business operations, the WeChat Official Platform has introduced a personalized menu interface. Through this interface, developers can enable different user groups of an Official Account to see different custom menus.

Developers can set the menu displayed to users based on the following conditions:
- User tags (Developer business requirements can be fulfilled using user tags)
- You can use the standard custom menu query interface to retrieve the default menu and all personalized menu information. For details, please refer to the Custom Menu Query Interface documentation.
- You can use the standard custom menu deletion interface to delete all custom menus (including the default menu and all personalized menus). For details, please refer to the Custom Menu Deletion Interface documentation.

> Note: To protect personal privacy, the personalized menu feature for Official Accounts no longer supports filtering based on private data such as gender, region, or language. Specific adjustments are as follows:
> 1. When creating a menu, any matching condition that includes private information will be rejected, and error code 65320 will be returned;
> 2. For already created menus, if they contain private information, they will automatically become invalid; if they do not contain private information, they will continue to match normally;
> 3. Developers can still use the test interface normally to retrieve the menu seen by fans;
> 4. When querying personalized menus, all rules are displayed normally.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/menu/addconditional?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.menu.addConditional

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
    "Example": "ACCESS_TOKEN",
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
    "Description": "First-level menu array (1-3 items)"
  },
  {
    "Parameter": "matchrule",
    "Type": "object",
    "Required": "Yes",
    "Description": "Menu matching rules (at least one non-empty field)"
  }
]
```

">

### Body.button(Array) `Object Payload`

First-level menu array (1-3 items)

```json
[
  {
    "Parameter": "type",
    "Type": "string",
    "Required": "No",
    "Example": "click",
    "Description": "Menu response action type (mutually exclusive with \u0000INLINECODE_3\u0000)",
    "Enum": "click\nview\nscancode_push\nscancode_waitmsg\npic_sysphoto\npic_photo_or_album\npic_weixin\nlocation_select\nmedia_id\narticle_id\narticle_view_limited"
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Required": "Yes",
    "Example": "Today's Songs",
    "Description": "Menu title, not exceeding 16 bytes; sub-menu title not exceeding 60 bytes",
    "Enum": "-"
  },
  {
    "Parameter": "key",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Menu KEY value, used for message interface push, not exceeding 128 bytes. Required for click types.",
    "Enum": "-"
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Web link, users can open the link by clicking the menu, not exceeding 1024 bytes. When type is \u0000INLINECODE_4\u0000, old version clients that do not support Mini Program will open this url. Required for \u0000INLINECODE_5\u0000 and \u0000INLINECODE_6\u0000 types.",
    "Enum": "-"
  },
  {
    "Parameter": "media_id",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_7\u0000 returned by the call to the new permanent material interface. Required for \u0000INLINECODE_8\u0000 type and \u0000INLINECODE_9\u0000 type",
    "Enum": "-"
  },
  {
    "Parameter": "appid",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Mini Program appid (only configurable by verified Official Accounts), required for \u0000INLINECODE_10\u0000 type",
    "Enum": "-"
  },
  {
    "Parameter": "pagepath",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Mini Program page path, required for \u0000INLINECODE_11\u0000 type",
    "Enum": "-"
  },
  {
    "Parameter": "article_id",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_12\u0000 obtained after publishing, required for \u0000INLINECODE_13\u0000 type and \u0000INLINECODE_14\u0000 type",
    "Enum": "-"
  },
  {
    "Parameter": "sub_button",
    "Type": "objarray",
    "Required": "No",
    "Example": "-",
    "Description": "Second-level menu structure array",
    "Enum": "-"
  }
]
```

### Body.matchrule `Object Payload`

Menu matching rules (at least one non-empty field)

```json
[
  {
    "Parameter": "tag_id",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "User tag ID, which can be obtained via the user tag management interface"
  },
  {
    "Parameter": "client_platform_type",
    "Type": "string",
    "Required": "No",
    "Example": "1",
    "Description": "Client version, currently specific to system type: IOS(1), Android(2), Others(3). If left blank, no matching will be performed"
  }
]
```

__sub_button">

### Body.button(Array).sub_button `Object Payload`

Second-level menu structure array

```json
[
  {
    "Parameter": "type",
    "Type": "string",
    "Required": "Yes",
    "Example": "click",
    "Description": "Menu response action type (same as first-level menu \u0000INLINECODE_17\u0000)"
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Required": "Yes",
    "Example": "Today's Songs",
    "Description": "Menu title, not exceeding 16 bytes; sub-menu title not exceeding 60 bytes"
  },
  {
    "Parameter": "key",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Menu KEY value, used for message interface push, not exceeding 128 bytes. Required for click types."
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Web link, users can open the link by clicking the menu, not exceeding 1024 bytes. When type is \u0000INLINECODE_18\u0000, old version clients that do not support Mini Program will open this url. Required for \u0000INLINECODE_19\u0000 and \u0000INLINECODE_20\u0000 types."
  },
  {
    "Parameter": "media_id",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_21\u0000 returned by the call to the new permanent material interface. Required for \u0000INLINECODE_22\u0000 type and \u0000INLINECODE_23\u0000 type"
  },
  {
    "Parameter": "appid",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Mini Program appid (only configurable by verified Official Accounts), required for \u0000INLINECODE_24\u0000 type"
  },
  {
    "Parameter": "pagepath",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Mini Program page path, required for \u0000INLINECODE_25\u0000 type"
  },
  {
    "Parameter": "article_id",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_26\u0000 obtained after publishing, required for \u0000INLINECODE_27\u0000 type and \u0000INLINECODE_28\u0000 type"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "menuid",
    "Type": "string",
    "Example": "208379533",
    "Description": "Menu ID"
  },
  {
    "Parameter": "errcode",
    "Type": "number",
    "Example": "-",
    "Description": "Error code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Example": "-",
    "Description": "Error description"
  }
]
```

## 4. Notes

1. Personalized menus require the WeChat client version to be iPhone 6.2.2 or higher, Android 6.2.4 or higher. Other versions of WeChat are not currently supported.
2. The menu refresh strategy is as follows: When a user enters the Official Account chat page or profile page, if the last menu fetch request was made more than 5 minutes ago, the system will fetch the menu again. If the menu has been updated, the client's menu will be refreshed. During testing, you can try unfollowing the Official Account and then following it again to see the effect after creation.
3. For regular Official Accounts, the daily limit for the new personalized menu creation interface is 2000 calls, the deletion interface is 2000 calls, and the personalized menu matching result test interface is 20000 calls.
4. For security reasons, all personalized menus for a single Official Account can only be set to redirect to links under a maximum of 3 domains.
5. A default menu must be created before creating personalized menus (a default menu refers to a menu created using the standard custom menu creation interface). If the default menu is deleted, all personalized menus will also be deleted.
6. The personalized menu interface supports user tags. Please note that if a user has more than one tag, the last assigned tag will be used for matching.

> Personalized menu updates will overwrite previous ones. For example, if an Official Account publishes the default menu, Personalized Menu 1, Personalized Menu 2, and Personalized Menu 3 in sequence, when a user enters the Official Account page, the system will start matching from Personalized Menu 3. If Personalized Menu 3 matches successfully, it will be returned directly; otherwise, the system will continue trying to match Personalized Menu 2, until a menu is successfully matched. Based on this matching rule, to avoid confusion regarding menu effective times, a personalized menu editing API will not be provided. Developers need to republish the complete configuration when updating menus.

### Supplementary Explanation

The `media_id` of permanent graphic news (news) types in `button` is no longer supported. Please use `article_id` instead.
The `matchrule` has seven fields, all of which can be empty, but they cannot all be empty; at least one matching information field must not be empty.
`country`, `province`, and `city` constitute region information, which will be verified in the order of `country`, `province`, and `city` according to the content of the region information table. Region information is verified from large to small; smaller fields can be left blank, meaning if province information is filled in, country information is also required and must match, but city information can be left blank. For example, "China Guangdong Guangzhou" and "China Guangdong" are valid region information, while "China Guangzhou" is invalid because city information is filled in but province information is missing. Please [click to download](http://wximg.gtimg.com/shake_tv/mpwiki/areainfo.zip) the region information table.

## 5. Code Example

### 5.1 Return value on successful creation

Request Example

```json
{
    "button": [
        {
            "type": "click",
            "name": "Today's Songs",
            "key": "V1001_TODAY_MUSIC"
        },
        {
            "name": "Menu",
            "sub_button": [
                {
                    "type": "view",
                    "name": "Search",
                    "url": "http://www.soso.com/"
                },
                {
                    "type": "miniprogram",
                    "name": "wxa",
                    "url": "http://mp.weixin.qq.com",
                    "appid": "wx286b93c14bbf93aa",
                    "pagepath": "pages/lunar/index"
                },
                {
                    "type": "click",
                    "name": "Give us a like",
                    "key": "V1001_GOOD"
                }
            ]
        }
    ],
    "matchrule": {
        "tag_id": "2",
        "sex": "1",
        "country": "China",
        "province": "Guangdong",
        "city": "Guangzhou",
        "client_platform_type": "2",
        "language": "zh_CN"
    }
}
```

Response Example

``` json
{
  "menuid": "208379533"
}
```

### 5.2 Return value on creation failure

Request Example

```json
{
    "button": [
        {
            "type": "click",
            "name": "Today's Songs",
            "key": "V1001_TODAY_MUSIC"
        },
        {
            "name": "Menu",
            "sub_button": [
                {
                    "type": "view",
                    "name": "Search",
                    "url": "http://www.soso.com/"
                },
                {
                    "type": "miniprogram",
                    "name": "wxa",
                    "url": "http://mp.weixin.qq.com",
                    "appid": "wx286b93c14bbf93aa",
                    "pagepath": "pages/lunar/index"
                },
                {
                    "type": "click",
                    "name": "Give us a like",
                    "key": "V1001_GOOD"
                }
            ]
        }
    ],
    "matchrule": {
        "tag_id": "2",
        "sex": "1",
        "country": "China",
        "province": "Guangdong",
        "city": "Guangzhou",
        "client_platform_type": "2",
        "language": "zh_CN"
    }
}
```

Response Example

``` json
{
  "errcode":65320,
  "errmsg":"match rule violates privacy"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System busy. Please wait a moment and try again."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Error in AppSecret when obtaining access_token, or invalid access_token. Please carefully verify the correctness of the AppSecret, or check if you are calling the interface for the appropriate Official Account."
  },
  {
    "Error Code": "40007",
    "Error Description": "invalid media_id",
    "Solution": "Invalid media file ID"
  },
  {
    "Error Code": "40016",
    "Error Description": "invalid button size",
    "Solution": "Invalid number of buttons"
  },
  {
    "Error Code": "40017",
    "Error Description": "invalid button type",
    "Solution": "Invalid button type"
  },
  {
    "Error Code": "40018",
    "Error Description": "invalid button name size",
    "Solution": "Invalid button name length"
  },
  {
    "Error Code": "40019",
    "Error Description": "invalid button key size",
    "Solution": "Invalid button KEY length"
  },
  {
    "Error Code": "40020",
    "Error Description": "invalid button url size",
    "Solution": "Invalid button URL length"
  },
  {
    "Error Code": "40023",
    "Error Description": "invalid sub button size",
    "Solution": "Invalid number of sub-menu buttons"
  },
  {
    "Error Code": "40024",
    "Error Description": "invalid sub button type",
    "Solution": "Invalid sub-menu button type"
  },
  {
    "Error Code": "40027",
    "Error Description": "invalid sub button url size",
    "Solution": "Invalid sub-menu button URL length"
  },
  {
    "Error Code": "40033",
    "Error Description": "invalid charset. please check your request  if include \\uxxxx will create fail!",
    "Solution": "Invalid request characters. Characters in \\uxxxx format are not allowed"
  },
  {
    "Error Code": "40054",
    "Error Description": "invalid sub button url domain",
    "Solution": "Invalid sub-menu button url domain"
  },
  {
    "Error Code": "40055",
    "Error Description": "invalid button url domain",
    "Solution": "Invalid menu button url domain"
  },
  {
    "Error Code": "53600",
    "Error Description": "Invalid Article ID",
    "Solution": "Invalid graphic news ID"
  },
  {
    "Error Code": "65320",
    "Error Description": "match rule violates privacy",
    "Solution": "Matching rules contain private fields"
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
