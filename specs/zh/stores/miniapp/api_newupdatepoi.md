# 更新门店信息

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：newupdatepoi

本接口用于更新门店信息

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/wxa/update_store?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：8-10、13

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
    "参数名": "poi_id",
    "类型": "string",
    "必填": "是",
    "说明": "为门店小程序添加门店，审核成功后返回的门店id"
  },
  {
    "参数名": "pic_list",
    "类型": "string",
    "必填": "是",
    "说明": "门店图片，可传多张图片，字段是一个 json 字符串"
  },
  {
    "参数名": "contract_phone",
    "类型": "string",
    "必填": "是",
    "说明": "联系电话"
  },
  {
    "参数名": "hour",
    "类型": "string",
    "必填": "是",
    "说明": "营业时间，格式11:11-12:12"
  },
  {
    "参数名": "card_id",
    "类型": "string",
    "必填": "是",
    "说明": "卡券id，如果不需要添加卡券，该参数可为空 目前仅开放支持会员卡、买单和刷卡支付券，不支持自定义code，需要先去公众平台卡券后台创建cardid"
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
    "参数名": "data",
    "类型": "object",
    "说明": "更新信息"
  }
]
```

### Res.data `Object Payload`

更新信息

```json
[
  {
    "参数名": "has_audit_id",
    "类型": "number",
    "说明": "是否需要审核(1表示需要，0表示不需要)"
  },
  {
    "参数名": "audit_id",
    "类型": "number",
    "说明": "审核单id"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
  "map_poi_id":"5938314494307741153",
  "poi_id":"472671857",
  "hour":"10:00-21:00",
  "contract_phone":"123456",
  "pic_list":"{\"list\":[\"http://mmbiz.qpic.cn/mmbiz_jpg/tW66AWvE2K4EJxIYOVpiaGOkfg0iayibiaP2xHOChvbmKQD5uh8ymibbEKlTTPmjTdQ8ia43sULLeG1pT2psOfPic4kTw/0?wx_fmt=jpeg\"]}"
}
```

返回示例

``` json
{
  "errcode" : 0,
  "errmsg" : "ok",
  "data" : {
    "has_audit_id":1,
    "audit_id":1111
  }
}
```

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
  {
    "错误码": "-1",
    "错误描述": "system error",
    "解决方案": "系统繁忙，此时请开发者稍候再试"
  },
  {
    "错误码": "40001",
    "错误描述": "invalid credential  access_token isinvalid or not latest",
    "解决方案": "获取 access_token 时 AppSecret 错误，或者 access_token 无效。请开发者认真比对 AppSecret 的正确性，或查看是否正在为恰当的公众号调用接口"
  },
  {
    "错误码": "40097",
    "错误描述": "invalid args",
    "解决方案": "参数错误"
  },
  {
    "错误码": "65115",
    "错误描述": "poi_id is not exist",
    "解决方案": "门店不存在"
  },
  {
    "错误码": "65118",
    "错误描述": "store status is invalid",
    "解决方案": "该门店状态不允许更新"
  },
  {
    "错误码": "85053",
    "错误描述": "please apply merchant first",
    "解决方案": "请先成功创建门店后再调用"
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
