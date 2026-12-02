# 缴费订单退款

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：nontaxrefund

本接口用于缴费订单退款

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/nontax/refund?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口不支持第三方平台调用。

## 2. 请求参数

### 查询参数 `Query String Parameters`

```json
[
  {
    "参数名": "access_token",
    "类型": "string",
    "必填": "是",
    "说明": "接口调用凭证，可使用 [access_token](/doc/service/api/base/api_getaccesstoken)"
  }
]
```

### 请求体 `Request Payload`

```json
[
  {
    "参数名": "appid",
    "类型": "string",
    "必填": "是",
    "说明": "appid"
  },
  {
    "参数名": "order_id",
    "类型": "string",
    "必填": "是",
    "说明": "订单号"
  },
  {
    "参数名": "reason",
    "类型": "string",
    "必填": "是",
    "说明": "退款原因"
  },
  {
    "参数名": "refund_fee",
    "类型": "number",
    "必填": "否",
    "说明": "退款金额（单位是分），部分退款时必填"
  },
  {
    "参数名": "refund_out_id",
    "类型": "string",
    "必填": "否",
    "说明": "退款单号（每笔部分退款唯一），部分退款时必填"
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
    "说明": "返回码"
  },
  {
    "参数名": "errmsg",
    "类型": "string",
    "说明": "返回码描述"
  },
  {
    "参数名": "refund_order_id",
    "类型": "string",
    "说明": "退款订单号"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
    "appid":"wx6cc9648de104270d",
    "order_id":"AQCAGxwqp6-aBeIKDJ7fvb6x3dZt",
    "reason":"线上线下重复缴费，解档票据号为DA01651861"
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
    "错误码": "40001",
    "错误描述": "invalid credential  access_token isinvalid or not latest",
    "解决方案": "access_token 无效或不为最新获取的 access_token，请开发者确认access_token的有效性"
  }
]
```

## 7. 适用范围

本接口在不同账号类型下的可调用情况：

```json
[
  {
    "小程序": "仅认证",
    "公众号": "仅认证",
    "服务号": "仅认证"
  }
]
```

- 仅认证：表示仅允许企业主体已认证账号调用，未认证或不支持认证的账号无法调用。
- 其他未明确声明的账号类型，如无特殊说明，均不可调用此接口。
