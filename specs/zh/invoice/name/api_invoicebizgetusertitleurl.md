# 录入抬头到用户微信

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：invoicebizgetusertitleurl

本接口用于获取添加存储发票抬头信息的链接，需将返回链接发送给用户确认

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/card/invoice/biz/getusertitleurl?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：26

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
    "参数名": "title",
    "类型": "string",
    "必填": "否",
    "说明": "发票抬头，user_fill为0时必填"
  },
  {
    "参数名": "phone",
    "类型": "string",
    "必填": "否",
    "说明": "联系方式，必须是数字或“-”"
  },
  {
    "参数名": "tax_no",
    "类型": "string",
    "必填": "否",
    "说明": "税号，必须是15-20位数字或者英文字母"
  },
  {
    "参数名": "addr",
    "类型": "string",
    "必填": "否",
    "说明": "地址"
  },
  {
    "参数名": "bank_type",
    "类型": "string",
    "必填": "否",
    "说明": "银行类型"
  },
  {
    "参数名": "bank_no",
    "类型": "string",
    "必填": "否",
    "说明": "银行号码"
  },
  {
    "参数名": "user_fill",
    "类型": "number",
    "必填": "否",
    "说明": "0:企业设置的抬头，1:用户自己填写抬头"
  },
  {
    "参数名": "out_title_id",
    "类型": "string",
    "必填": "否",
    "说明": "开票码"
  }
]
```

## 3. 返回参数

### 返回体 `Response Payload`

```json
[
  {
    "参数名": "url",
    "类型": "string",
    "说明": "用户确认链接"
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

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
  "tax_no": "1286715052",
  "addr": "abc",
  "title": "用户抬头",
  "bank_type":"银行",
  "phone":"123456"
}
```

返回示例

``` json
{
  "url":"https://xxx",
  "errcode": 0,
  "errcode": "ok"
}
```

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
  {
    "错误码": "40001",
    "错误描述": "invalid credential",
    "解决方案": "不合法的凭证类型"
  }
]
```

## 7. 适用范围

本接口在不同账号类型下的可调用情况：

```json
[
  {
    "公众号": "✔",
    "服务号": "✔",
    "移动应用": "✔"
  }
]
```

- ✔：该账号可调用此接口。
- 其他未明确声明的账号类型，如无特殊说明，均不可调用此接口。
