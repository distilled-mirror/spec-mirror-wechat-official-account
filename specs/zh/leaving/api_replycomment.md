# 回复评论

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：replycomment

本接口用于回复评论

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/cgi-bin/comment/reply/add?access_token=ACCESS_TOKEN
```

### 云调用

- 调用方法：officialAccount.comment.reply

- 出入参和 HTTPS 调用相同，调用方式可查看 [云调用](/doc/oplatform/developers/dev/cloudCall.md) 说明文档。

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
    "参数名": "msg_data_id",
    "类型": "number",
    "必填": "是",
    "说明": "群发返回的msg_data_id"
  },
  {
    "参数名": "index",
    "类型": "number",
    "必填": "否",
    "说明": "多图文时，用来指定第几篇图文，从0开始，不带默认操作该msg_data_id的第一篇图文"
  },
  {
    "参数名": "user_comment_id",
    "类型": "number",
    "必填": "是",
    "说明": "评论id"
  },
  {
    "参数名": "content",
    "类型": "string",
    "必填": "是",
    "说明": "回复内容"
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

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
  "msg_data_id" : MSG_DATA_ID,
  "index": 0,
  "user_comment_id": COMMENT_ID,
  "content": "内容"
} 
```

返回示例

``` json
{ 
  "errcode": 0,
  "errmsg" : ""
} 
```

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
  {
    "错误码": "45009",
    "错误描述": "reach max api daily quota limit",
    "解决方案": "超出接口每日调用限制"
  },
  {
    "错误码": "88000",
    "错误描述": "without comment privilege",
    "解决方案": "没有留言权限"
  },
  {
    "错误码": "88001",
    "错误描述": "msg_data is not exists",
    "解决方案": "该图文不存在"
  },
  {
    "错误码": "88005",
    "错误描述": "already reply",
    "解决方案": "已经回复过了"
  },
  {
    "错误码": "88007",
    "错误描述": "reply content beyond max len or content len is zero",
    "解决方案": "回复超过长度限制或为0"
  },
  {
    "错误码": "88008",
    "错误描述": "comment is not exists",
    "解决方案": "该评论不存在"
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
