# 获取自定义菜单配置

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：getMenu

使用接口创建自定义菜单后，开发者还可使用接口查询自定义菜单的结构。

## 1. 调用方式

### HTTPS 调用

```bash
GET https://api.weixin.qq.com/cgi-bin/menu/get?access_token=ACCESS_TOKEN
```

### 云调用

- 调用方法：officialAccount.menu.get

- 出入参和 HTTPS 调用相同，调用方式可查看 [云调用](/doc/oplatform/developers/dev/cloudCall.md) 说明文档。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：15

- 服务商获得其中之一权限集授权后，可通过使用 [authorizer_access_token](/doc/oplatform/developers/dev/AuthorizerAccessToken.md) 代商家进行调用，具体可查看 [第三方调用](/doc/oplatform/Third-party_Platforms/2.0/Before_Develop/call_interface.md) 说明文档。

## 2. 请求参数

### 查询参数 `Query String Parameters`

```json
[
  {
    "参数名": "access_token",
    "类型": "string",
    "必填": "是",
    "说明": "接口调用凭证，可使用 [access_token](/doc/service/api/base/api_getaccesstoken)、[authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.md)"
  }
]
```

### 请求体 `Request Payload`

无

## 3. 返回参数

### 返回体 `Response Payload`

```json
[
  {
    "参数名": "menu",
    "类型": "object",
    "说明": "默认菜单信息"
  },
  {
    "参数名": "conditionalmenu",
    "类型": "objarray",
    "说明": "个性化菜单列表"
  }
]
```

### Res.menu `Object Payload`

默认菜单信息

```json
[
  {
    "参数名": "button",
    "类型": "objarray",
    "说明": "一级菜单数组(1-3个)"
  }
]
```

">

### Res.conditionalmenu(Array) `Object Payload`

个性化菜单列表

```json
[
  {
    "参数名": "button",
    "类型": "objarray",
    "说明": "一级菜单数组(1-3个)"
  },
  {
    "参数名": "matchrule",
    "类型": "object",
    "说明": "菜单匹配规则(至少一个非空字段)"
  }
]
```

">

### Res.menu.button(Array) `Object Payload`

一级菜单数组(1-3个)

```json
[
  {
    "参数名": "type",
    "类型": "string",
    "示例": "click",
    "说明": "菜单的响应动作类型（与 sub_button 互斥）",
    "枚举": "click\nview\nscancode_push\nscancode_waitmsg\npic_sysphoto\npic_photo_or_album\npic_weixin\nlocation_select\nmedia_id\narticle_id\narticle_view_limited"
  },
  {
    "参数名": "name",
    "类型": "string",
    "示例": "今日歌曲",
    "说明": "菜单标题，不超过16个字节，子菜单不超过60个字节",
    "枚举": "-"
  },
  {
    "参数名": "key",
    "类型": "string",
    "示例": "-",
    "说明": "菜单KEY值，用于消息接口推送，不超过128字节。click等点击类型必须。",
    "枚举": "-"
  },
  {
    "参数名": "url",
    "类型": "string",
    "示例": "-",
    "说明": "网页链接，用户点击菜单可打开链接，不超过1024字节。 type为miniprogram时，不支持小程序的老版本客户端将打开本url。view、miniprogram类型必填。",
    "枚举": "-"
  },
  {
    "参数名": "media_id",
    "类型": "string",
    "示例": "-",
    "说明": "调用新增永久素材接口返回的合法media_id。media_id类型和view_limited类型必须",
    "枚举": "-"
  },
  {
    "参数名": "appid",
    "类型": "string",
    "示例": "-",
    "说明": "小程序的appid（仅认证公众号可配置），miniprogram类型必须",
    "枚举": "-"
  },
  {
    "参数名": "pagepath",
    "类型": "string",
    "示例": "-",
    "说明": "小程序的页面路径，miniprogram类型必须",
    "枚举": "-"
  },
  {
    "参数名": "article_id",
    "类型": "string",
    "示例": "-",
    "说明": "发布后获得的合法 article_id，article_id类型和article_view_limited类型必须",
    "枚举": "-"
  },
  {
    "参数名": "sub_button",
    "类型": "objarray",
    "示例": "-",
    "说明": "二级菜单结构体数组",
    "枚举": "-"
  }
]
```

__sub_button">

### Res.menu.button(Array).sub_button `Object Payload`

二级菜单结构体数组

```json
[
  {
    "参数名": "type",
    "类型": "string",
    "示例": "click",
    "说明": "菜单的响应动作类型（同一级菜单的 type）"
  },
  {
    "参数名": "name",
    "类型": "string",
    "示例": "今日歌曲",
    "说明": "菜单标题，不超过16个字节，子菜单不超过60个字节"
  },
  {
    "参数名": "key",
    "类型": "string",
    "示例": "-",
    "说明": "菜单KEY值，用于消息接口推送，不超过128字节。click等点击类型必须。"
  },
  {
    "参数名": "url",
    "类型": "string",
    "示例": "-",
    "说明": "网页链接，用户点击菜单可打开链接，不超过1024字节。 type为miniprogram时，不支持小程序的老版本客户端将打开本url。view、miniprogram类型必填。"
  },
  {
    "参数名": "media_id",
    "类型": "string",
    "示例": "-",
    "说明": "调用新增永久素材接口返回的合法media_id。media_id类型和view_limited类型必须"
  },
  {
    "参数名": "appid",
    "类型": "string",
    "示例": "-",
    "说明": "小程序的appid（仅认证公众号可配置），miniprogram类型必须"
  },
  {
    "参数名": "pagepath",
    "类型": "string",
    "示例": "-",
    "说明": "小程序的页面路径，miniprogram类型必须"
  },
  {
    "参数名": "article_id",
    "类型": "string",
    "示例": "-",
    "说明": "发布后获得的合法 article_id，article_id类型和article_view_limited类型必须"
  }
]
```

__button">

### Res.conditionalmenu(Array).button `Object Payload`

一级菜单数组(1-3个)

```json
[
  {
    "参数名": "type",
    "类型": "string",
    "示例": "click",
    "说明": "菜单的响应动作类型（与 sub_button 互斥）",
    "枚举": "click\nview\nscancode_push\nscancode_waitmsg\npic_sysphoto\npic_photo_or_album\npic_weixin\nlocation_select\nmedia_id\narticle_id\narticle_view_limited"
  },
  {
    "参数名": "name",
    "类型": "string",
    "示例": "今日歌曲",
    "说明": "菜单标题，不超过16个字节，子菜单不超过60个字节",
    "枚举": "-"
  },
  {
    "参数名": "key",
    "类型": "string",
    "示例": "-",
    "说明": "菜单KEY值，用于消息接口推送，不超过128字节。click等点击类型必须。",
    "枚举": "-"
  },
  {
    "参数名": "url",
    "类型": "string",
    "示例": "-",
    "说明": "网页链接，用户点击菜单可打开链接，不超过1024字节。 type为miniprogram时，不支持小程序的老版本客户端将打开本url。view、miniprogram类型必填。",
    "枚举": "-"
  },
  {
    "参数名": "media_id",
    "类型": "string",
    "示例": "-",
    "说明": "调用新增永久素材接口返回的合法media_id。media_id类型和view_limited类型必须",
    "枚举": "-"
  },
  {
    "参数名": "appid",
    "类型": "string",
    "示例": "-",
    "说明": "小程序的appid（仅认证公众号可配置），miniprogram类型必须",
    "枚举": "-"
  },
  {
    "参数名": "pagepath",
    "类型": "string",
    "示例": "-",
    "说明": "小程序的页面路径，miniprogram类型必须",
    "枚举": "-"
  },
  {
    "参数名": "article_id",
    "类型": "string",
    "示例": "-",
    "说明": "发布后获得的合法 article_id，article_id类型和article_view_limited类型必须",
    "枚举": "-"
  },
  {
    "参数名": "sub_button",
    "类型": "objarray",
    "示例": "-",
    "说明": "二级菜单结构体数组",
    "枚举": "-"
  }
]
```

__button__sub_button">

### Res.conditionalmenu(Array).button.sub_button `Object Payload`

二级菜单结构体数组

```json
[
  {
    "参数名": "type",
    "类型": "string",
    "示例": "click",
    "说明": "菜单的响应动作类型（同一级菜单的 type）"
  },
  {
    "参数名": "name",
    "类型": "string",
    "示例": "今日歌曲",
    "说明": "菜单标题，不超过16个字节，子菜单不超过60个字节"
  },
  {
    "参数名": "key",
    "类型": "string",
    "示例": "-",
    "说明": "菜单KEY值，用于消息接口推送，不超过128字节。click等点击类型必须。"
  },
  {
    "参数名": "url",
    "类型": "string",
    "示例": "-",
    "说明": "网页链接，用户点击菜单可打开链接，不超过1024字节。 type为miniprogram时，不支持小程序的老版本客户端将打开本url。view、miniprogram类型必填。"
  },
  {
    "参数名": "media_id",
    "类型": "string",
    "示例": "-",
    "说明": "调用新增永久素材接口返回的合法media_id。media_id类型和view_limited类型必须"
  },
  {
    "参数名": "appid",
    "类型": "string",
    "示例": "-",
    "说明": "小程序的appid（仅认证公众号可配置），miniprogram类型必须"
  },
  {
    "参数名": "pagepath",
    "类型": "string",
    "示例": "-",
    "说明": "小程序的页面路径，miniprogram类型必须"
  },
  {
    "参数名": "article_id",
    "类型": "string",
    "示例": "-",
    "说明": "发布后获得的合法 article_id，article_id类型和article_view_limited类型必须"
  }
]
```

__matchrule">

### Res.conditionalmenu(Array).matchrule `Object Payload`

菜单匹配规则(至少一个非空字段)

```json
[
  {
    "参数名": "tag_id",
    "类型": "string",
    "示例": "-",
    "说明": "用户标签的id，可通过用户标签管理接口获取"
  },
  {
    "参数名": "client_platform_type",
    "类型": "string",
    "示例": "1",
    "说明": "客户端版本，当前只具体到系统型号：IOS(1), Android(2),Others(3)，不填则不做匹配"
  }
]
```

## 4. 注意事项

在设置了个性化菜单后，使用本自定义菜单查询接口可以获取默认菜单和全部个性化菜单信息。

## 5. 代码示例

### 5.1 查询默认菜单

请求示例

无

返回示例

``` json
{
  "menu": {
    "button": [
      {
        "type": "click",
        "name": "今日歌曲",
        "key": "V1001_TODAY_MUSIC",
        "sub_button": []
      }
    ]
  }
}
```

### 5.2 查询个性化菜单

请求示例

无

返回示例

``` json
{
  "menu": {
    "button": [
      {
        "type": "click",
        "name": "今日歌曲",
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
          "name": "今日歌曲",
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

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
  {
    "错误码": "0",
    "错误描述": "ok",
    "解决方案": "正常"
  }
]
```

## 7. 适用范围

本接口在不同账号类型下的可调用情况：

```json
[
  {
    "公众号": "仅认证",
    "服务号": "✔"
  }
]
```

- 仅认证：表示仅允许企业主体已认证账号调用，未认证或不支持认证的账号无法调用。
- ✔：该账号可调用此接口。
- 其他未明确声明的账号类型，如无特殊说明，均不可调用此接口。
