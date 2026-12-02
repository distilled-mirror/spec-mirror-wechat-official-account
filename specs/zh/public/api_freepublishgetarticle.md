# 获取已发布图文信息

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：freepublishGetarticle

本接口用于获取已发布的图文信息

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/cgi-bin/freepublish/getarticle?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：7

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
    "参数名": "article_id",
    "类型": "string",
    "必填": "是",
    "示例": "ARTICLE_ID",
    "说明": "要获取的草稿的article_id"
  }
]
```

## 3. 返回参数

### 返回体 `Response Payload`

```json
[
  {
    "参数名": "news_item",
    "类型": "objarray",
    "说明": "图文信息集合"
  },
  {
    "参数名": "errcode",
    "类型": "number",
    "说明": "错误码"
  },
  {
    "参数名": "errmsg",
    "类型": "string",
    "说明": "错误描述"
  }
]
```

">

### Res.news_item(Array) `Object Payload`

图文信息集合

```json
[
  {
    "参数名": "title",
    "类型": "string",
    "说明": "标题"
  },
  {
    "参数名": "author",
    "类型": "string",
    "说明": "作者"
  },
  {
    "参数名": "digest",
    "类型": "string",
    "说明": "图文消息的摘要，仅有单图文消息才有摘要，多图文此处为空。如果本字段为没有填写，则默认抓取正文前54个字。"
  },
  {
    "参数名": "content",
    "类型": "string",
    "说明": "图文消息的具体内容，支持HTML标签，必须少于2万字符，小于1M，且此处会去除JS,涉及图片url必须来源 \"上传图文消息内的图片获取URL\"接口获取。外部图片url将被过滤。 图片消息则仅支持纯文本和部分特殊功能标签如商品，商品个数不可超过50个"
  },
  {
    "参数名": "content_source_url",
    "类型": "string",
    "说明": "图文消息的原文地址，即点击“阅读原文”后的URL"
  },
  {
    "参数名": "thumb_media_id",
    "类型": "string",
    "说明": "图文消息的封面图片素材id（必须是永久MediaID）"
  },
  {
    "参数名": "thumb_url",
    "类型": "string",
    "说明": "图文消息的封面图片URL"
  },
  {
    "参数名": "need_open_comment",
    "类型": "number",
    "说明": "是否打开评论，0不打开(默认)，1打开"
  },
  {
    "参数名": "only_fans_can_comment",
    "类型": "number",
    "说明": "是否粉丝才可评论，0所有人可评论(默认)，1粉丝才可评论"
  },
  {
    "参数名": "url",
    "类型": "string",
    "说明": "草稿的临时链接"
  },
  {
    "参数名": "is_deleted",
    "类型": "boolean",
    "说明": "该图文是否被删除"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
  "article_id": "ARTICLE_ID"
}
```

返回示例

``` json
{
  "news_item": [
    {
      "title": "TITLE",
      "author": "AUTHOR",
      "digest": "DIGEST",
      "content": "CONTENT",
      "content_source_url": "CONTENT_SOURCE_URL",
      "thumb_media_id": "THUMB_MEDIA_ID",
      "thumb_url": "THUMB_URL",
      "show_cover_pic": 1,
      "need_open_comment": 0,
      "only_fans_can_comment": 0,
      "url": "URL",
      "is_deleted": false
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
    "解决方案": "成功"
  },
  {
    "错误码": "48001",
    "错误描述": "api unauthorized",
    "解决方案": "api 功能未授权，请确认公众号/服务号已获得该接口，可以在「公众平台官网 - 开发者中心页」中查看接口权限"
  },
  {
    "错误码": "53600",
    "错误描述": "Article ID 无效",
    "解决方案": "无效的文章ID"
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

注意：2025年7月起，个人主体账号、企业主体未认证账号及不支持认证的账号将被回收调用权限。
