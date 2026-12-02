# 发送订阅通知

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：sendNewSubscribeMsg

发送订阅通知

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/cgi-bin/message/subscribe/bizsend?access_token=ACCESS_TOKEN
```

### 云调用

- 调用方法：subscribeMessage.bizsend

- 出入参和 HTTPS 调用相同，调用方式可查看 [云调用](/doc/oplatform/developers/dev/cloudCall.md) 说明文档。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：89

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
    "参数名": "template_id",
    "类型": "string",
    "必填": "是",
    "说明": "所需下发的订阅模板id"
  },
  {
    "参数名": "page",
    "类型": "string",
    "必填": "否",
    "说明": "点击模板卡片后的跳转页面，仅限本小程序内的页面。支持带参数,（示例index?foo=bar）。该字段不填则模板无跳转"
  },
  {
    "参数名": "touser",
    "类型": "string",
    "必填": "是",
    "说明": "接收者（用户）的 openid"
  },
  {
    "参数名": "data",
    "类型": "object",
    "必填": "是",
    "说明": "模板内容，格式形如{\n        \"phrase3\": {\n            \"value\": \"审核通过\"\n        },\n        \"name1\": {\n            \"value\": \"订阅\"\n        },\n        \"date2\": {\n            \"value\": \"2019-12-25 09:42\"\n        }\n    }"
  },
  {
    "参数名": "miniprogram_state",
    "类型": "string",
    "必填": "是",
    "说明": "跳转小程序类型：developer为开发版；trial为体验版；formal为正式版；默认为正式版"
  },
  {
    "参数名": "lang",
    "类型": "string",
    "必填": "是",
    "说明": "进入小程序查看”的语言类型，支持zh_CN(简体中文)、en_US(英文)、zh_HK(繁体中文)、zh_TW(繁体中文)，默认为zh_CN"
  }
]
```

### Body.data `Object Payload`

模板内容，格式形如{
        "phrase3": {
            "value": "审核通过"
        },
        "name1": {
            "value": "订阅"
        },
        "date2": {
            "value": "2019-12-25 09:42"
        }
    }

```json
[
  {
    "参数名": "thing.DATA",
    "类型": "string",
    "必填": "否",
    "说明": "事物，可汉字、数字、字母或符号组合，20个以内字符"
  },
  {
    "参数名": "number.DATA",
    "类型": "number",
    "必填": "否",
    "说明": "数字，只能数字，可带小数，32位以内数字"
  },
  {
    "参数名": "symbol.DATA",
    "类型": "string",
    "必填": "否",
    "说明": "符号，5位以内，除中文、英文、数字外的常见符号，不能带有换行等控制字符"
  },
  {
    "参数名": "character_string.DATA",
    "类型": "string",
    "必填": "否",
    "说明": "字符串，可数字、字母或符号组合，32位以内数字、字母或符号"
  },
  {
    "参数名": "time.DATA",
    "类型": "string",
    "必填": "否",
    "说明": "时间，24小时制时间格式（支持+年月日），支持HH:MM:SS或者HH:MM，支持填时间段，两个时间点之间用“~”符号连接，例如：「15:01」或「2019年10月1日 15:01」"
  },
  {
    "参数名": "date.DATA",
    "类型": "string",
    "必填": "否",
    "说明": "日期，年月日格式（支持+24小时制时间），支持填时间段，两个时间点之间用‘-’、‘/’、‘.’符号连接，例如：「2019年10月1日」或「2019年10月1日 15:01」"
  },
  {
    "参数名": "amount.DATA",
    "类型": "string",
    "必填": "否",
    "说明": "金额，1个币种符号+10位以内纯数字，可带小数，结尾可带“元”"
  },
  {
    "参数名": "phone_number.DATA",
    "类型": "string",
    "必填": "否",
    "说明": "电话号码，17位以内，数字、符号，例：+86-0766-66888866"
  },
  {
    "参数名": "car_number.DATA",
    "类型": "string",
    "必填": "否",
    "说明": "车牌号码，8位以内，第一位与最后一位可为汉字，其余为字母或数字，如：粤A8Z888挂"
  },
  {
    "参数名": "name.DATA",
    "类型": "string",
    "必填": "否",
    "说明": "姓名，中文名10个汉字内；纯英文名20个字母内；中文和字母混合按中文名算，10个字内"
  },
  {
    "参数名": "phrase.DATA",
    "类型": "string",
    "必填": "否",
    "说明": "汉字，5个以内纯汉字，例如：配送中"
  },
  {
    "参数名": "letter.DATA",
    "类型": "string",
    "必填": "否",
    "说明": "字母，32位以内字母"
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
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
  {
           "touser":"OPENID",
           "template_id":"ngqIpbwh8bUfcSsECmogfXcV14J0tQlEpBO27izEYtY",
           "page":"http://weixin.qq.com/download",  
           "miniprogram":{
             "appid":"xiaochengxuappid12345",
             "pagepath":"index?foo=bar"
           },
           "client_msg_id":"MSG_000001",
           "data":{

                   "keyword1":{
                       "value":"巧克力"
                   },
                   "keyword2": {
                       "value":"39.8元"
                   },
                   "keyword3": {
                       "value":"2014年9月22日"
                   }
           }
       }
```

返回示例

``` json
{
  "errcode":0,
  "errmsg":"ok"
}
```

## 6. 错误码

此接口没有特殊错误码，可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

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
