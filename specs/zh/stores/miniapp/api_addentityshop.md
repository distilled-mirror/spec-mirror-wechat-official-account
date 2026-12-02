# 新增门店

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：addentityshop

本接口用于新增门店

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/wxa/add_store?access_token=ACCESS_TOKEN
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
    "参数名": "map_poi_id",
    "类型": "string",
    "必填": "是",
    "说明": "从腾讯地图换取的位置点id， 即search_map_poi接口返回的sosomap_poi_uid字段"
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
    "参数名": "credential",
    "类型": "string",
    "必填": "是",
    "说明": "经营资质证件号"
  },
  {
    "参数名": "company_name",
    "类型": "string",
    "必填": "否",
    "说明": "主体名字，如果复用公众号主体，则company_name为空，如果不复用公众号主体，则company_name为具体的主体名字"
  },
  {
    "参数名": "card_id",
    "类型": "string",
    "必填": "是",
    "说明": "卡券id，如果不需要添加卡券，该参数可为空 目前仅开放支持会员卡、买单和刷卡支付券，不支持自定义code，需要先去公众平台卡券后台创建cardid"
  },
  {
    "参数名": "qualification_list",
    "类型": "array",
    "必填": "否",
    "说明": "相关证明材料   临时素材mediaid 不复用公众号主体时，才需要填 支持0~5个mediaid，例如mediaid1 或 mediaid2"
  },
  {
    "参数名": "poi_id",
    "类型": "string",
    "必填": "否",
    "说明": "如果是从门店管理迁移门店到门店小程序，则需要填该字段"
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
    "说明": "新增信息"
  }
]
```

### Res.data `Object Payload`

新增信息

```json
[
  {
    "参数名": "audit_id",
    "类型": "number",
    "说明": "审核id"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
  "poi_id": "",
  "map_poi_id": "2880741500279549033",
  "pic_list":"{\"list\":[\"http://mmbiz.qpic.cn/mmbiz_jpg/tW66AWvE2K4EJxIYOVpiaGOkfg0iayibiaP2xHOChvbmKQD5uh8ymibbEKlTTPmjTdQ8ia43sULLeG1pT2psOfPic4kTw/0?wx_fmt=jpeg\"]}",
  "contract_phone": "1111222222",
  "credential": "22883878-0",
  "qualification_list": "RTZgKZ386yFn5kQSWLTxe4bqxwgzGBjs3OE02cg9CVQk1wRVE3c8fjUFX7jvpi-P"
}
```

返回示例

``` json
{
  "errcode" : 0,
  "errmsg" : "ok",
  "data" : {
    "audit_id":111
  }
}
```

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
  {
    "错误码": "40001",
    "错误描述": "invalid credential  access_token isinvalid or not latest",
    "解决方案": "获取 access_token 时 AppSecret 错误，或者 access_token 无效。请开发者认真比对 AppSecret 的正确性，或查看是否正在为恰当的公众号调用接口"
  },
  {
    "错误码": "85038",
    "错误描述": "store has added",
    "解决方案": "请勿添加重复门店"
  },
  {
    "错误码": "85039",
    "错误描述": "store has added by others",
    "解决方案": "此门店状态不能被获取信息"
  },
  {
    "错误码": "85040",
    "错误描述": "store has added by yourseld",
    "解决方案": "此门店已被绑定，无需重复绑定"
  },
  {
    "错误码": "85041",
    "错误描述": "credential has used",
    "解决方案": "该经营资质已添加，请勿重复添加"
  },
  {
    "错误码": "85042",
    "错误描述": "nearby reach limit",
    "解决方案": "附近地点添加数量达到上线，无法继续添加。"
  },
  {
    "错误码": "85054",
    "错误描述": "poi_id is null",
    "解决方案": "由于门店小程序还没升级成功，需要添写poi_id进行门店迁移"
  },
  {
    "错误码": "85055",
    "错误描述": "map_poi_id is invalid",
    "解决方案": "map_poi_id 无效"
  },
  {
    "错误码": "85056",
    "错误描述": "mediaid is invalid",
    "解决方案": "临时mediaid无效"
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
