# 批量获取报销发票信息

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：invoicereimbursegetinvoicebatch

通过该接口批量查询电子发票的结构化信息，并获取发票PDF文件。

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/card/invoice/reimburse/getinvoicebatch?access_token=ACCESS_TOKEN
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
    "参数名": "item_list",
    "类型": "objarray",
    "必填": "是",
    "说明": "发票列表"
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
    "说明": "错误描述"
  },
  {
    "参数名": "item_list",
    "类型": "objarray",
    "说明": "发票信息"
  }
]
```

">

### Res.item_list(Array) `Object Payload`

发票信息

```json
[
  {
    "参数名": "card_id",
    "类型": "string",
    "说明": "发票id"
  },
  {
    "参数名": "begin_time",
    "类型": "number",
    "说明": "发票的有效期起始时间"
  },
  {
    "参数名": "end_time",
    "类型": "number",
    "说明": "发票的有效期截止时间"
  },
  {
    "参数名": "openid",
    "类型": "string",
    "说明": "用户标识"
  },
  {
    "参数名": "type",
    "类型": "string",
    "说明": "发票的类型，如广东增值税普通发票"
  },
  {
    "参数名": "payee",
    "类型": "string",
    "说明": "发票的收款方"
  },
  {
    "参数名": "detail",
    "类型": "string",
    "说明": "发票详情"
  },
  {
    "参数名": "user_info",
    "类型": "object",
    "说明": "用户可在发票票面看到的主要信息"
  }
]
```

__user_info">

### Res.item_list(Array).user_info `Object Payload`

用户可在发票票面看到的主要信息

```json
[
  {
    "参数名": "fee",
    "类型": "number",
    "说明": "发票的金额，以分为单位"
  },
  {
    "参数名": "title",
    "类型": "string",
    "说明": "发票的抬头"
  },
  {
    "参数名": "billing_time",
    "类型": "number",
    "说明": "发票的开票时间，为10位时间戳（utc+8）"
  },
  {
    "参数名": "billing_no",
    "类型": "string",
    "说明": "发票的发票号码；数电发票传20位发票号码"
  },
  {
    "参数名": "billing_code",
    "类型": "string",
    "说明": "发票的发票代码；数电发票发票代码为空"
  },
  {
    "参数名": "info",
    "类型": "objarray",
    "说明": "商品详情结构"
  },
  {
    "参数名": "fee_without_tax",
    "类型": "number",
    "说明": "不含税金额，以分为单位"
  },
  {
    "参数名": "tax",
    "类型": "number",
    "说明": "税额，以分为单位"
  },
  {
    "参数名": "pdf_url",
    "类型": "string",
    "说明": "这张发票对应的PDF_URL"
  },
  {
    "参数名": "trip_pdf_ur",
    "类型": "string",
    "说明": "其它消费凭证附件对应的URL，如行程单、水单等"
  },
  {
    "参数名": "check_code",
    "类型": "string",
    "说明": "校验码，发票pdf右上角，开票日期下的校验码；数电发票发票校验码为空"
  },
  {
    "参数名": "buyer_number",
    "类型": "string",
    "说明": "购买方纳税人识别号"
  },
  {
    "参数名": "buyer_address_and_phone",
    "类型": "string",
    "说明": "购买方地址、电话"
  },
  {
    "参数名": "buyer_bank_account",
    "类型": "string",
    "说明": "购买方开户行及账号"
  },
  {
    "参数名": "seller_number",
    "类型": "string",
    "说明": "销售方纳税人识别号"
  },
  {
    "参数名": "seller_address_and_phone",
    "类型": "string",
    "说明": "销售方地址、电话"
  },
  {
    "参数名": "seller_bank_account",
    "类型": "string",
    "说明": "销售方开户行及账号"
  },
  {
    "参数名": "remarks",
    "类型": "string",
    "说明": "备注，发票右下角初"
  },
  {
    "参数名": "cashier",
    "类型": "string",
    "说明": "收款人，发票左下角处"
  },
  {
    "参数名": "maker",
    "类型": "string",
    "说明": "开票人，发票下方处"
  },
  {
    "参数名": "reimburse_status",
    "类型": "string",
    "说明": "发票报销状态"
  }
]
```

__user_info__info">

### Res.item_list(Array).user_info.info `Object Payload`

商品详情结构

```json
[
  {
    "参数名": "name",
    "类型": "string",
    "说明": "项目的名称"
  },
  {
    "参数名": "num",
    "类型": "number",
    "说明": "项目的数量"
  },
  {
    "参数名": "unit",
    "类型": "string",
    "说明": "项目的单位，如个"
  },
  {
    "参数名": "price",
    "类型": "number",
    "说明": "项目的单价"
  }
]
```

## 4. 注意事项

发票状态码及状态含义如下：
|状态	|含义|
|---|---|
|INVOICE_REIMBURSE_INIT| 发票初始状态，未锁定，可提交报销|
|INVOICE_REIMBURSE_LOCK|	发票已锁定，无法重复提交报销|
|INVOICE_REIMBURSE_CLOSURE|	发票已核销，从用户卡包中移除|

## 5. 代码示例

请求示例

``` json
{
    "item_list": [
        {
            "card_id": "pjZ8Yt7KKEXWMpETmwG2ZZxX2m6E",
            "encrypt_code": "O/mPnGTpBu22a1szmK2 "
        },
        {
            "card_id": "pjZ8YtxSguaLUaaDqzeAf385soJM",
            "encrypt_code": "O/mPnGTpBu22a1szmK2ogz "
        }
    ]
}
```

返回示例

``` json
{
    "errcode": 0,
    "errmsg": "ok",
    "item_list": [
        {
            "user_info": {
                "fee": 123,
                "title": "灌哥发票",
                "billing_time": 1504085973,
                "billing_no": "1504085973",
                "billing_code": "aabbccdd",
                "info": [
                    {
                        "name": "牙膏",
                        "num": 3,
                        "unit": "个",
                        "price": 10000
                    }
                ],
                "fee_without_tax": 2345, 
                "tax": 123, 
                "detail": "项目", 
                "pdf_url": "http://pdfurl", 
                "reimburse_status": "INVOICE_REIMBURSE_INIT", 
                "order_id": "1504085935", 
                "check_code": "check_code", 
                "buyer_number": "buyer_number"
            }, 
            "card_id": "pjZ8Yt7KKEXWMpETmwG2ZZxX2m6E", 
            "openid": "oZI8Fj8L63WugQsljlzzfCcw3AkQ", 
            "type": "广东省增值税普通发票", 
            "payee": "测试-收款方", 
            "detail": "detail"
        }, 
        {
            "user_info": {
                "fee": 123, 
                "title": "灌哥发票", 
                "billing_time": 1504083578, 
                "billing_no": "1504083578", 
                "billing_code": "aabbccdd", 
                "info": [
                    {
                        "name": "牙膏", 
                        "num": 3, 
                        "unit": "个", 
                        "price": 10000
                    }
                ], 
                "fee_without_tax": 2345, 
                "tax": 123, 
                "detail": "项目", 
                "pdf_url": " http://pdfurl", 
                "reimburse_status": "INVOICE_REIMBURSE_INIT", 
                "order_id": "1504083522", 
                "check_code": "check_code", 
                "buyer_number": "buyer_number"
            }, 
            "card_id": "pjZ8YtxSguaLUaaDqzeAf385soJM", 
            "openid": "oZI8Fj8L63WugQsljlzzfCcw3AkQ", 
            "type": "广东省增值税普通发票", 
            "payee": "测试-收款方", 
            "detail": "detail"
        }
    ]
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
    "错误码": "72015",
    "错误描述": "unauthorized create invoice",
    "解决方案": "没有操作发票的权限"
  },
  {
    "错误码": "72017",
    "错误描述": "invalid invoice title",
    "解决方案": "发票抬头不一致"
  },
  {
    "错误码": "72023",
    "错误描述": "invoice has been lock by others",
    "解决方案": "发票已被其他公众号锁定"
  },
  {
    "错误码": "72024",
    "错误描述": "invoice status error",
    "解决方案": "发票状态错误"
  }
]
```

## 7. 适用范围

本接口在不同账号类型下的可调用情况：

```json
[
  {
    "小程序": "仅认证",
    "公众号": "✔",
    "服务号": "✔",
    "移动应用": "✔"
  }
]
```

- 仅认证：表示仅允许企业主体已认证账号调用，未认证或不支持认证的账号无法调用。
- ✔：该账号可调用此接口。
- 其他未明确声明的账号类型，如无特殊说明，均不可调用此接口。
