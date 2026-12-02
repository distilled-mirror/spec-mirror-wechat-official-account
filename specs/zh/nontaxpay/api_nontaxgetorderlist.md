# 获取缴费订单列表

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：nontaxgetorderlist

本接口用于获取缴费订单列表

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/nontax/getorderlist?access_token=ACCESS_TOKEN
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
    "参数名": "region_code",
    "类型": "string",
    "必填": "是",
    "说明": "行政区划代码"
  },
  {
    "参数名": "department_code",
    "类型": "string",
    "必填": "是",
    "说明": "执收单位编码"
  },
  {
    "参数名": "payment_notice_no",
    "类型": "string",
    "必填": "否",
    "说明": "缴费通知书编号（缴费通知书编号和订单号必须二选一。如果没有缴费通知书编号，则填订单号）"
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
    "参数名": "order_id_list",
    "类型": "array",
    "说明": "已下单的订单id列表"
  },
  {
    "参数名": "paid_order_id",
    "类型": "string",
    "说明": "已支付的订单id"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
    "appid": "wx5f6e43071809a9dd",
    "payment_notice_no": "34000019081115065040",
    "department_code": "065080906",
    "region_code": "340000"
}
```

返回示例

``` json
{
    "errcode": 0,
    "errmsg": "ok",
    "order_id_list": [
        "AQCAxFJwcrQqI2BkDAqRH-UhDq2D",
        "AQAAgrVxcrRuhXBkDAqRH-UhDq2D",
        "AQCAFxFzcrQqI2BkDAqRH-UhDq2D",
        "AQCA5_3kcrSQCxMJDAGMadMAAAAA",
        "AQCA6ADlcrQqI2BkDAGMadMAAAAA",
        "AQCA62hwdbQqI2BkDAqRH-U4tE4p"
	],
    "paid_order_id": "AQCA62hwdbQqI2BkDAqRH-U4tE4p"
}
```

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
  {
    "错误码": "0",
    "错误描述": "ok或者in a normal state",
    "解决方案": "ok是指从不正常变成正常 in a normal state是指本来就正常"
  },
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
