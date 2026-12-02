# 测试个性化菜单匹配结果

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：tryMatchMenu

测试用户看到的菜单配置

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/cgi-bin/menu/trymatch?access_token=ACCESS_TOKEN
```

### 云调用

- 调用方法：officialAccount.menu.tryMatch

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

```json
[
  {
    "参数名": "user_id",
    "类型": "string",
    "必填": "是",
    "示例": "weixin",
    "说明": "用户OpenID或微信号"
  }
]
```

## 3. 返回参数

### 返回体 `Response Payload`

```json
[
  {
    "参数名": "button",
    "类型": "objarray",
    "说明": "-"
  }
]
```

">

### Res.button(Array) `Object Payload`

```json
[
  {
    "参数名": "name",
    "类型": "string",
    "示例": "今日歌曲",
    "说明": "菜单标题，不超过16个字节，子菜单不超过60个字节",
    "枚举": "-"
  },
  {
    "参数名": "type",
    "类型": "string",
    "示例": "click",
    "说明": "菜单的响应动作类型（与 sub_button 互斥）",
    "枚举": "click\nview\nscancode_push\nscancode_waitmsg\npic_sysphoto\npic_photo_or_album\npic_weixin\nlocation_select\nmedia_id\narticle_id\narticle_view_limited"
  },
  {
    "参数名": "sub_button",
    "类型": "objarray",
    "示例": "-",
    "说明": "二级菜单结构体数组",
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
  }
]
```

__sub_button">

### Res.button(Array).sub_button `Object Payload`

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

## 4. 注意事项

1. 每日测试限制20000次
2. 包含已废除字段的菜单也将自动失效，不再被匹配。这一点也将体现在本测试接口中。

## 5. 代码示例

请求示例

``` json
{
  "user_id":"weixin"
}
```

返回示例

```json
{
    "button": [
        {
            "type": "view", 
            "name": "tx", 
            "url": "http://www.qq.com/", 
            "sub_button": [ ]
        }, 
        {
            "type": "view", 
            "name": "tx", 
            "url": "http://www.qq.com/", 
            "sub_button": [ ]
        }, 
        {
            "type": "view", 
            "name": "tx", 
            "url": "http://www.qq.com/", 
            "sub_button": [ ]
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
    "解决方案": "ok"
  }
]
```

## 7. 适用范围

本接口在不同账号类型下的可调用情况：

```json
[
  {
    "公众号": "仅认证",
    "服务号": "仅认证"
  }
]
```

- 仅认证：表示仅允许企业主体已认证账号调用，未认证或不支持认证的账号无法调用。
- 其他未明确声明的账号类型，如无特殊说明，均不可调用此接口。
