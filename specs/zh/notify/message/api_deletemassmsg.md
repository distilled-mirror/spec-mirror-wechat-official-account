# 删除群发消息

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：deleteMassMsg

群发之后，随时可以通过该接口删除群发。

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/cgi-bin/message/mass/delete?access_token=ACCESS_TOKEN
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
    "参数名": "msg_id",
    "类型": "number",
    "必填": "否",
    "说明": "发送出去的消息ID"
  },
  {
    "参数名": "article_idx",
    "类型": "number",
    "必填": "是",
    "说明": "要删除的内容在消息中的位置，第一篇编号为1，该字段不填或填0会删除全部内容"
  },
  {
    "参数名": "url",
    "类型": "string",
    "必填": "否",
    "说明": "要删除的内容url，当msg_id未指定时该参数才生效"
  }
]
```

## 3. 返回参数

### 返回体 `Response Payload`

```json
[
  {
    "参数名": "errcode",
    "类型": "number",
    "说明": "错误码"
  },
  {
    "参数名": "errmsg",
    "类型": "string",
    "说明": "错误信息"
  }
]
```

## 4. 注意事项

1. `msg_id`和 `url`中必须有一个参数有传值，当两个参数都有值时只有`msg_id`有效。
2. `article_idx`只有在 `msg_id` 有传值的时候才生效。
3. 只有通过 api 发送的并且已经发送成功的消息才能删除。
4. 删除消息是将消息的正文内容失效，已经收到的用户，还是能在其本地看到消息卡片。
5. 删除群发消息只能删除文章和视频消息，其他类型的消息一经发送，无法删除。
6. 如果多次群发发送的是一个文章，那么删除其中一次群发，就会删除掉这个内容，导致所有群发都失效。

## 5. 代码示例

请求示例

``` json
{
   "msg_id":30124,
   "article_idx":2
}
```

返回示例

``` json
{
   "errcode":0,
   "errmsg":"ok"
}
```

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
  {
    "错误码": "0",
    "错误描述": "ok",
    "解决方案": "ok是指从不正常变成正常 in a normal state是指本来就正常"
  },
  {
    "错误码": "40001",
    "错误描述": "invalid credential  access_token isinvalid or not latest",
    "解决方案": "access_token 无效或不为最新获取的 access_token，请开发者确认access_token的有效性"
  },
  {
    "错误码": "40008",
    "错误描述": "invalid message type",
    "解决方案": "不合法的消息类型"
  },
  {
    "错误码": "40059",
    "错误描述": "invalid msg id",
    "解决方案": "参数 msg_id 传参有误"
  },
  {
    "错误码": "40060",
    "错误描述": "invalid article idx",
    "解决方案": "删除单篇内容时，指定的 article_idx 不合法"
  },
  {
    "错误码": "40065",
    "错误描述": "invalid msg status",
    "解决方案": "文章状态异常，不允许删除"
  },
  {
    "错误码": "40101",
    "错误描述": "missing parameter",
    "解决方案": "缺少必填参数"
  },
  {
    "错误码": "40204",
    "错误描述": "can not delete wash or rumor article",
    "解决方案": "不允许删除洗稿文或谣言文"
  },
  {
    "错误码": "41001",
    "错误描述": "access_token missing",
    "解决方案": "缺少 access_token 参数"
  },
  {
    "错误码": "42001",
    "错误描述": "access_token expired",
    "解决方案": "access_token 超时，请检查 access_token 的有效期，请参考基础支持 - 获取 access_token 中，对 access_token 的详细机制说明"
  },
  {
    "错误码": "45009",
    "错误描述": "reach max api daily quota limit",
    "解决方案": "超出接口每日调用限制"
  },
  {
    "错误码": "48001",
    "错误描述": "api unauthorized",
    "解决方案": "api 功能未授权，请确认公众号/服务号已获得该接口，可以在「公众平台官网 - 开发者中心页」中查看接口权限"
  },
  {
    "错误码": "48004",
    "错误描述": "api forbidden for irregularities view detail on mp.weixin.qq.com",
    "解决方案": "api 接口被封禁，请登录 mp.weixin.qq.com 查看详情"
  },
  {
    "错误码": "50002",
    "错误描述": "user limited",
    "解决方案": "用户受限，可能是用户帐号被冻结或注销"
  },
  {
    "错误码": "61004",
    "错误描述": "access clientip is not registered",
    "解决方案": "第三方平台出口IP未设置"
  },
  {
    "错误码": "9500001",
    "错误描述": "delete same article at the same time",
    "解决方案": "稍后再试"
  },
  {
    "错误码": "268488001",
    "错误描述": "system busy, please try later",
    "解决方案": "系统繁忙，请稍后再试"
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
