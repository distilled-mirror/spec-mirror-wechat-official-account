# 获取授权页链接

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：notaxinvoicegetauthurl

此接口用于获取授权页链接，让用户跳转到授权页。

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/nontax/getbillauthurl?access_token=ACCESS_TOKEN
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
    "参数名": "s_pappid",
    "类型": "String",
    "必填": "是",
    "说明": "财政局id，需要找财政局提供"
  },
  {
    "参数名": "order_id",
    "类型": "String",
    "必填": "是",
    "说明": "订单id"
  },
  {
    "参数名": "money",
    "类型": "Int",
    "必填": "是",
    "说明": "订单金额，以分为单位"
  },
  {
    "参数名": "timestamp",
    "类型": "Int",
    "必填": "是",
    "说明": "时间戳"
  },
  {
    "参数名": "source",
    "类型": "String",
    "必填": "是",
    "说明": "开票来源，web：公众号开票，app：app开票"
  },
  {
    "参数名": "redirect_url",
    "类型": "String",
    "必填": "否",
    "说明": "授权成功后跳转页面"
  },
  {
    "参数名": "ticket",
    "类型": "String",
    "必填": "是",
    "说明": "Api_ticket，参考获取api_ticket接口获取"
  }
]
```

## 3. 返回参数

### 返回体 `Response Payload`

```json
[
  {
    "参数名": "errcode",
    "类型": "Int",
    "说明": "错误码"
  },
  {
    "参数名": "errmsg",
    "类型": "String",
    "说明": "错误信息"
  },
  {
    "参数名": "auth_url",
    "类型": "String",
    "说明": "授权链接"
  },
  {
    "参数名": "expire_time",
    "类型": "Int",
    "说明": "过期时间，单位为秒，授权链接会在一段时间之后过期"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
    "s_pappid": "wxabcd",
    "order_id": "1234",
    "money": 11,
    "timestamp": 1474875876,
    "source": "web",
    "redirect_url": "https://mp.weixin.qq.com",
    "ticket": "tttt"
}
```

返回示例

``` json
{
    "errcode": 0, 
    "errmsg": "ok", 
    "auth_url": "http://auth_url",
    "expire_time": 7200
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
    "公众号": "需申请",
    "服务号": "需申请"
  }
]
```

- 需申请：表示该账号类型需提交此场景的申请并审核通过后方可调用。
- 其他未明确声明的账号类型，如无特殊说明，均不可调用此接口。
