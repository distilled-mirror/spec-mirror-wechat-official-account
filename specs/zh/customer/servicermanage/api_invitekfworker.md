# 邀请绑定客服账号

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：invitekfworker

本接口用于邀请微信号绑定客服账号

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/customservice/kfaccount/inviteworker?access_token=ACCESS_TOKEN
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

```json
[
  {
    "参数名": "kf_account",
    "类型": "string",
    "必填": "是",
    "说明": "完整客服帐号，格式为：帐号前缀@公众号微信号"
  },
  {
    "参数名": "invite_wx",
    "类型": "string",
    "必填": "是",
    "说明": "接收绑定邀请的客服微信号"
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
    "kf_account" : "test1@test",
    "invite_wx" : "test_kfwx"
 }
```

返回示例

``` json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
  {
    "错误码": "65407",
    "错误描述": "the wechat user have been one of your workers",
    "解决方案": "已是公众号客服"
  },
  {
    "错误码": "65408",
    "错误描述": "you have already invited the wechat user",
    "解决方案": "已发送邀请"
  },
  {
    "错误码": "65409",
    "错误描述": "wechat account invalid",
    "解决方案": "无效微信号"
  },
  {
    "错误码": "65410",
    "错误描述": "too many custom service accounts bound by the worker",
    "解决方案": "绑定数量超限"
  },
  {
    "错误码": "65411",
    "错误描述": "a effective invitation to bind the custom service account exists",
    "解决方案": "存在待确认邀请"
  },
  {
    "错误码": "65412",
    "错误描述": "the custom service account have been bound by a wechat user",
    "解决方案": "已绑定微信号"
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
