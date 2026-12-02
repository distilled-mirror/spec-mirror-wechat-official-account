# Get Custom Menu Configuration

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getMenu

After creating a custom menu via the API, developers can also use the API to query the custom menu structure.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/cgi-bin/menu/get?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.menu.get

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

None

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "menu",
    "Type": "object",
    "Description": "Default menu information"
  },
  {
    "Parameter": "conditionalmenu",
    "Type": "objarray",
    "Description": "Personalized menu list"
  }
]
```

### Res.menu `Object Payload`

Default menu information

```json
[
  {
    "Parameter": "button",
    "Type": "objarray",
    "Description": "First-level menu array (1-3 items)"
  }
]
```

">

### Res.conditionalmenu(Array) `Object Payload`

Personalized menu list

```json
[
  {
    "Parameter": "button",
    "Type": "objarray",
    "Description": "First-level menu array (1-3 items)"
  },
  {
    "Parameter": "matchrule",
    "Type": "object",
    "Description": "Menu matching rules (at least one non-empty field)"
  }
]
```

">

### Res.menu.button(Array) `Object Payload`

First-level menu array (1-3 items)

```json
[
  {
    "Parameter": "type",
    "Type": "string",
    "Example": "click",
    "Description": "Menu response action type (mutually exclusive with \u0000INLINECODE_6\u0000)",
    "Enum": "click\nview\nscancode_push\nscancode_waitmsg\npic_sysphoto\npic_photo_or_album\npic_weixin\nlocation_select\nmedia_id\narticle_id\narticle_view_limited"
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Example": "Today's Song",
    "Description": "Menu title, not exceeding 16 bytes; sub-menus not exceeding 60 bytes",
    "Enum": "-"
  },
  {
    "Parameter": "key",
    "Type": "string",
    "Example": "-",
    "Description": "Menu KEY value, used for message API push, not exceeding 128 bytes. Required for click and similar types.",
    "Enum": "-"
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Example": "-",
    "Description": "Web link. Clicking the menu opens this link, not exceeding 1024 bytes. When type is \u0000INLINECODE_7\u0000, old clients that do not support Mini Program will open this URL. Required for \u0000INLINECODE_8\u0000 and \u0000INLINECODE_9\u0000 types.",
    "Enum": "-"
  },
  {
    "Parameter": "media_id",
    "Type": "string",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_10\u0000 returned by the Add Permanent Media API. Required for \u0000INLINECODE_11\u0000 type and \u0000INLINECODE_12\u0000 type.",
    "Enum": "-"
  },
  {
    "Parameter": "appid",
    "Type": "string",
    "Example": "-",
    "Description": "App ID of Mini Program (only configurable for certified official accounts). Required for \u0000INLINECODE_13\u0000 type.",
    "Enum": "-"
  },
  {
    "Parameter": "pagepath",
    "Type": "string",
    "Example": "-",
    "Description": "Page path of Mini Program. Required for \u0000INLINECODE_14\u0000 type.",
    "Enum": "-"
  },
  {
    "Parameter": "article_id",
    "Type": "string",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_15\u0000 obtained after publishing. Required for \u0000INLINECODE_16\u0000 type and \u0000INLINECODE_17\u0000 type.",
    "Enum": "-"
  },
  {
    "Parameter": "sub_button",
    "Type": "objarray",
    "Example": "-",
    "Description": "Second-level menu structure array",
    "Enum": "-"
  }
]
```

__sub_button">

### Res.menu.button(Array).sub_button `Object Payload`

Second-level menu structure array

```json
[
  {
    "Parameter": "type",
    "Type": "string",
    "Example": "click",
    "Description": "Menu response action type (same as the first-level menu's \u0000INLINECODE_19\u0000)"
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Example": "Today's Song",
    "Description": "Menu title, not exceeding 16 bytes; sub-menus not exceeding 60 bytes"
  },
  {
    "Parameter": "key",
    "Type": "string",
    "Example": "-",
    "Description": "Menu KEY value, used for message API push, not exceeding 128 bytes. Required for click and similar types."
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Example": "-",
    "Description": "Web link. Clicking the menu opens this link, not exceeding 1024 bytes. When type is \u0000INLINECODE_20\u0000, old clients that do not support Mini Program will open this URL. Required for \u0000INLINECODE_21\u0000 and \u0000INLINECODE_22\u0000 types."
  },
  {
    "Parameter": "media_id",
    "Type": "string",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_23\u0000 returned by the Add Permanent Media API. Required for \u0000INLINECODE_24\u0000 type and \u0000INLINECODE_25\u0000 type."
  },
  {
    "Parameter": "appid",
    "Type": "string",
    "Example": "-",
    "Description": "App ID of Mini Program (only configurable for certified official accounts). Required for \u0000INLINECODE_26\u0000 type."
  },
  {
    "Parameter": "pagepath",
    "Type": "string",
    "Example": "-",
    "Description": "Page path of Mini Program. Required for \u0000INLINECODE_27\u0000 type."
  },
  {
    "Parameter": "article_id",
    "Type": "string",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_28\u0000 obtained after publishing. Required for \u0000INLINECODE_29\u0000 type and \u0000INLINECODE_30\u0000 type."
  }
]
```

__button">

### Res.conditionalmenu(Array).button `Object Payload`

First-level menu array (1-3 items)

```json
[
  {
    "Parameter": "type",
    "Type": "string",
    "Example": "click",
    "Description": "Menu response action type (mutually exclusive with \u0000INLINECODE_32\u0000)",
    "Enum": "click\nview\nscancode_push\nscancode_waitmsg\npic_sysphoto\npic_photo_or_album\npic_weixin\nlocation_select\nmedia_id\narticle_id\narticle_view_limited"
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Example": "Today's Song",
    "Description": "Menu title, not exceeding 16 bytes; sub-menus not exceeding 60 bytes",
    "Enum": "-"
  },
  {
    "Parameter": "key",
    "Type": "string",
    "Example": "-",
    "Description": "Menu KEY value, used for message API push, not exceeding 128 bytes. Required for click and similar types.",
    "Enum": "-"
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Example": "-",
    "Description": "Web link. Clicking the menu opens this link, not exceeding 1024 bytes. When type is \u0000INLINECODE_33\u0000, old clients that do not support Mini Program will open this URL. Required for \u0000INLINECODE_34\u0000 and \u0000INLINECODE_35\u0000 types.",
    "Enum": "-"
  },
  {
    "Parameter": "media_id",
    "Type": "string",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_36\u0000 returned by the Add Permanent Media API. Required for \u0000INLINECODE_37\u0000 type and \u0000INLINECODE_38\u0000 type.",
    "Enum": "-"
  },
  {
    "Parameter": "appid",
    "Type": "string",
    "Example": "-",
    "Description": "App ID of Mini Program (only configurable for certified official accounts). Required for \u0000INLINECODE_39\u0000 type.",
    "Enum": "-"
  },
  {
    "Parameter": "pagepath",
    "Type": "string",
    "Example": "-",
    "Description": "Page path of Mini Program. Required for \u0000INLINECODE_40\u0000 type.",
    "Enum": "-"
  },
  {
    "Parameter": "article_id",
    "Type": "string",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_41\u0000 obtained after publishing. Required for \u0000INLINECODE_42\u0000 type and \u0000INLINECODE_43\u0000 type.",
    "Enum": "-"
  },
  {
    "Parameter": "sub_button",
    "Type": "objarray",
    "Example": "-",
    "Description": "Second-level menu structure array",
    "Enum": "-"
  }
]
```

__button__sub_button">

### Res.conditionalmenu(Array).button.sub_button `Object Payload`

Second-level menu structure array

```json
[
  {
    "Parameter": "type",
    "Type": "string",
    "Example": "click",
    "Description": "Menu response action type (same as the first-level menu's \u0000INLINECODE_45\u0000)"
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Example": "Today's Song",
    "Description": "Menu title, not exceeding 16 bytes; sub-menus not exceeding 60 bytes"
  },
  {
    "Parameter": "key",
    "Type": "string",
    "Example": "-",
    "Description": "Menu KEY value, used for message API push, not exceeding 128 bytes. Required for click and similar types."
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Example": "-",
    "Description": "Web link. Clicking the menu opens this link, not exceeding 1024 bytes. When type is \u0000INLINECODE_46\u0000, old clients that do not support Mini Program will open this URL. Required for \u0000INLINECODE_47\u0000 and \u0000INLINECODE_48\u0000 types."
  },
  {
    "Parameter": "media_id",
    "Type": "string",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_49\u0000 returned by the Add Permanent Media API. Required for \u0000INLINECODE_50\u0000 type and \u0000INLINECODE_51\u0000 type."
  },
  {
    "Parameter": "appid",
    "Type": "string",
    "Example": "-",
    "Description": "App ID of Mini Program (only configurable for certified official accounts). Required for \u0000INLINECODE_52\u0000 type."
  },
  {
    "Parameter": "pagepath",
    "Type": "string",
    "Example": "-",
    "Description": "Page path of Mini Program. Required for \u0000INLINECODE_53\u0000 type."
  },
  {
    "Parameter": "article_id",
    "Type": "string",
    "Example": "-",
    "Description": "Valid \u0000INLINECODE_54\u0000 obtained after publishing. Required for \u0000INLINECODE_55\u0000 type and \u0000INLINECODE_56\u0000 type."
  }
]
```

__matchrule">

### Res.conditionalmenu(Array).matchrule `Object Payload`

Menu matching rules (at least one non-empty field)

```json
[
  {
    "Parameter": "tag_id",
    "Type": "string",
    "Example": "-",
    "Description": "User tag ID, can be obtained via the User Tag Management API."
  },
  {
    "Parameter": "client_platform_type",
    "Type": "string",
    "Example": "1",
    "Description": "Client version, currently specific to system type: iOS (1), Android (2), Others (3). If not filled, no matching is performed."
  }
]
```

## 4. Notes

After setting up personalized menus, this custom menu query API can retrieve information on the default menu and all personalized menus.

## 5. Code Example

### 5.1 Query Default Menu

Request Example

None

Response Example

``` json
{
  "menu": {
    "button": [
      {
        "type": "click",
        "name": "Today's Song",
        "key": "V1001_TODAY_MUSIC",
        "sub_button": []
      }
    ]
  }
}
```

### 5.2 Query Personalized Menu

Request Example

None

Response Example

``` json
{
  "menu": {
    "button": [
      {
        "type": "click",
        "name": "Today's Song",
        "key": "V1001_TODAY_MUSIC",
        "sub_button": []
      }
    ],
    "menuid": 208396938
  },
  "conditionalmenu": [
    {
      "button": [
        {
          "type": "click",
          "name": "Today's Song",
          "key": "V1001_TODAY_MUSIC",
          "sub_button": []
        }
      ],
      "matchrule": {
        "group_id": 2,
        "sex": 1
      },
      "menuid": 208396993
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
    "Error Description": "ok",
    "Solution": "Normal"
  }
]
```

## 7. Applicable Scope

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
