# CODE_TICKET换CODE接口

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：intp_marketcode_tickettocode

将用户扫码获得的临时票据转换为正式营销码

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/intp/marketcode/tickettocode
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：46

- 服务商获得其中之一权限集授权后，可通过使用 [authorizer_access_token](/doc/oplatform/developers/dev/AuthorizerAccessToken.md) 代商家进行调用，具体可查看 [第三方调用](/doc/oplatform/Third-party_Platforms/2.0/Before_Develop/call_interface.md) 说明文档。

## 2. 请求参数

### 查询参数 `Query String Parameters`

无

### 请求体 `Request Payload`

```json
[
  {
    "参数名": "openid",
    "类型": "string",
    "必填": "是",
    "说明": "用户的openid"
  },
  {
    "参数名": "code_ticket",
    "类型": "string",
    "必填": "是",
    "说明": "跳转时带上的code_ticket参数"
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
    "说明": "返回状态码,0"
  },
  {
    "参数名": "errmsg",
    "类型": "string",
    "说明": "错误提示,返回信息，如errcode不为0，则errmsg为错误信息"
  },
  {
    "参数名": "code",
    "类型": "string",
    "说明": "原始码,返回原始码数据，并返回对应的激活信息"
  },
  {
    "参数名": "application_id",
    "类型": "number",
    "说明": "申请单号"
  },
  {
    "参数名": "isv_application_id",
    "类型": "string",
    "说明": "外部单号"
  },
  {
    "参数名": "activity_name",
    "类型": "string",
    "说明": "活动名称"
  },
  {
    "参数名": "product_brand",
    "类型": "string",
    "说明": "商品品牌"
  },
  {
    "参数名": "product_title",
    "类型": "string",
    "说明": "商品标题"
  },
  {
    "参数名": "wxa_appid",
    "类型": "string",
    "说明": "小程序的appid"
  },
  {
    "参数名": "wxa_path",
    "类型": "string",
    "说明": "小程序的path"
  },
  {
    "参数名": "code_start",
    "类型": "number",
    "说明": "激活码段的起始位,如0（包含该值）"
  },
  {
    "参数名": "code_end",
    "类型": "number",
    "说明": "激活码段的结束位,如9999（包含该值）"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
  "code_ticket":"6cb4bc95e1f1abc97034cbe8fd484989",
  "openid":"oiV2luCau8Cx0TMOy9lvZSLqRcKc"
}
```

返回示例

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "code": "8",
  "code_start": 0,
  "code_end": 200,
  "activity_name": "test_name",
  "product_brand": "test_brand",
  "product_title": "test_title",
  "product_code": "test_code",
  "wxa_appid":"wx3sxjifjwojfsffef",
  "wxa_path":"pages/index/index"，
  "application_id":581865877,
  "isv_application_id":"test_id"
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

本接口支持「服务号（需申请）」账号类型调用。其他账号类型如无特殊说明，均不可调用。
