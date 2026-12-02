# 获取聊天记录

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：getMsgList

本接口用于获取客服聊天记录。

返回的聊天记录中，对于图片、语音、视频，分别展示成文本格式的[image]、[voice]、[video]。对于较可能包含重要信息的图片消息，后续将提供图片拉取URL

1.查询时间段不能超过24小时
2.每次最多获取10000条记录

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/customservice/msgrecord/getmsglist?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：1、6、19、100-101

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
    "参数名": "recordlist",
    "类型": "objarray",
    "说明": "消息内容"
  },
  {
    "参数名": "number",
    "类型": "number",
    "说明": "消息数量"
  },
  {
    "参数名": "msgid",
    "类型": "number",
    "说明": "消息id"
  }
]
```

">

### Res.recordlist(Array) `Object Payload`

消息内容

```json
[
  {
    "参数名": "openid",
    "类型": "string",
    "说明": "用户openid"
  },
  {
    "参数名": "opercode",
    "类型": "number",
    "说明": "操作码，2002（客服发送信息），2003（客服接收消息）"
  },
  {
    "参数名": "text",
    "类型": "string",
    "说明": "聊天记录"
  },
  {
    "参数名": "time",
    "类型": "number",
    "说明": "操作时间"
  },
  {
    "参数名": "worker",
    "类型": "string",
    "说明": "完整客服账号，格式为：账号前缀@公众号微信号"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
  "starttime": 1464710400,
  "endtime": 1464796800,
  "msgid": 1,
  "number": 10000
}
```

返回示例

``` json
{
  "recordlist": [
    {
      "openid": "oDF3iY9WMaswOPWjCIp_f3Bnpljk",
      "opercode": 2002,
      "text": "您好，客服test1为您服务。",
      "time": 1464710500,
      "worker": "test1@test"
    }
  ],
  "number": 10000,
  "msgid": 20165258
}
```

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
  {
    "错误码": "65400",
    "错误描述": "please enable new custom service or wait for a while if you have enabled",
    "解决方案": "没有开通或升级到新版客服功能"
  },
  {
    "错误码": "65416",
    "错误描述": "param invalid  please check",
    "解决方案": "查询参数不合法"
  },
  {
    "错误码": "65417",
    "错误描述": "it is too long from the starttime to endtime",
    "解决方案": "查询时间段超出限制"
  }
]
```

## 7. 适用范围

本接口在不同账号类型下的可调用情况：

```json
[
  {
    "小程序": "✔",
    "公众号": "仅认证",
    "服务号": "仅认证",
    "小游戏": "✔"
  }
]
```

- ✔：该账号可调用此接口。
- 仅认证：表示仅允许企业主体已认证账号调用，未认证或不支持认证的账号无法调用。
- 其他未明确声明的账号类型，如无特殊说明，均不可调用此接口。
