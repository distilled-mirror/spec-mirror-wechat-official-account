# 查询授权信息

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：invoiceBizGetAuthData

执收单位可以调用该接口查询订单是否有被用户授权。

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/card/invoice/getauthdata?access_token=ACCESS_TOKEN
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
    "示例": "ACCESS_TOKEN",
    "说明": "接口调用凭证，可使用 [access_token](/doc/service/api/base/api_getaccesstoken)、[authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.md)"
  }
]
```

### 请求体 `Request Payload`

```json
[
  {
    "参数名": "order_id",
    "类型": "string",
    "必填": "是",
    "说明": "订单order_id"
  },
  {
    "参数名": "s_pappid",
    "类型": "string",
    "必填": "是",
    "说明": "财政局id"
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
  },
  {
    "参数名": "invoice_status",
    "类型": "string",
    "说明": "发票状态"
  },
  {
    "参数名": "auth_time",
    "类型": "number",
    "说明": "授权时间戳"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
    "s_pappid": "wx123456",
    "order_id": "123456"
}
```

返回示例

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "invoice_status": "auth success",
  "auth_time": 1480342498
}
```

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
  {
    "错误码": "40078",
    "错误描述": "invalid card status",
    "解决方案": "card_id 未授权。 若开发者使用沙箱环境报此错误，主要因为未将调用接口的微信添加到测试把名单； 若开发者使用正式环境报此错误，主要原因可能为：调用接口公众号未开通卡券权限，或创建 card_id 与插卡时间间隔过短。"
  },
  {
    "错误码": "72015",
    "错误描述": "unauthorized create invoice",
    "解决方案": "没有操作权限，请检查是否已开通相应权限。"
  },
  {
    "错误码": "72031",
    "错误描述": "invalid params",
    "解决方案": "参数错误。可能为请求中包括无效的参数名称或包含不通过后台校验的参数值"
  },
  {
    "错误码": "72035",
    "错误描述": "biz reject insert",
    "解决方案": "财政电子票据已经被拒绝领取。若 order_id 被用作参数调用过拒绝领取接口，再使用此 order_id 插卡机会报此错误"
  },
  {
    "错误码": "72036",
    "错误描述": "invoice is busy",
    "解决方案": "财政电子票据正在被修改状态，请稍后再试"
  },
  {
    "错误码": "72038",
    "错误描述": "invoice order never auth",
    "解决方案": "订单没有授权，可能是财政局的s_pappid 、执收单位 appid 、订单 order_id 不匹配"
  },
  {
    "错误码": "72040",
    "错误描述": "invoice pdf error",
    "解决方案": "Pdf 无效，请提供真实有效的 pdf"
  },
  {
    "错误码": "72042",
    "错误描述": "billing_code and billing_no repeated",
    "解决方案": "票据号码和票据代码重复"
  },
  {
    "错误码": "72043",
    "错误描述": "billing_code or billing_no size error",
    "解决方案": "票据号码和票据代码错误"
  }
]
```

## 7. 适用范围

本接口在不同账号类型下的可调用情况：

```json
[
  {
    "公众号": "✔",
    "服务号": "✔"
  }
]
```

- ✔：该账号可调用此接口。
- 其他未明确声明的账号类型，如无特殊说明，均不可调用此接口。
