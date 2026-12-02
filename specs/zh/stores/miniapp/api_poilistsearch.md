# 搜索门店地图信息

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：poilistsearch

本接口用于搜索门店地图信息

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/wxa/search_map_poi?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：8-10、13、37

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
    "参数名": "districtid",
    "类型": "number",
    "必填": "是",
    "说明": "对应 拉取省市区信息接口 中的id字段"
  },
  {
    "参数名": "keyword",
    "类型": "string",
    "必填": "是",
    "说明": "搜索的关键词"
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
    "说明": "地图信息"
  }
]
```

### Res.data `Object Payload`

地图信息

```json
[
  {
    "参数名": "item",
    "类型": "objarray",
    "说明": "信息数组"
  }
]
```

">

### Res.data.item(Array) `Object Payload`

信息数组

```json
[
  {
    "参数名": "branch_name",
    "类型": "string",
    "说明": "门店名称"
  },
  {
    "参数名": "address",
    "类型": "string",
    "说明": "地址描述"
  },
  {
    "参数名": "longitude",
    "类型": "number",
    "说明": "经度"
  },
  {
    "参数名": "latitude",
    "类型": "number",
    "说明": "纬度"
  },
  {
    "参数名": "telephone",
    "类型": "string",
    "说明": "电话号码"
  },
  {
    "参数名": "category",
    "类型": "string",
    "说明": "类目"
  },
  {
    "参数名": "sosomap_poi_uid",
    "类型": "string",
    "说明": "地图点位id"
  },
  {
    "参数名": "data_supply",
    "类型": "number",
    "说明": "地图数据"
  },
  {
    "参数名": "pic_urls",
    "类型": "array",
    "说明": "门店图片列表"
  },
  {
    "参数名": "card_id_list",
    "类型": "array",
    "说明": "门店相应卡券列表"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
  "districtid":440105,
  "keyword":"x"
}
```

返回示例

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "data": {
    "item": [{
      "branch_name": "X-MAX工厂",
      "address": "广东省广州市海珠区怡安路172-174号怡安花园二、三层(中海名都)",
      "longitude": 113.274810791,
      "latitude": 23.1088695526,
      "telephone": " 020-89190388",
      "category": "运动健身:健身中心",
      "sosomap_poi_uid": "2708071440732747189",
      "data_supply": 2,
      "pic_urls": [],
      "card_id_list": []
    }]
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
  }
]
```

## 7. 适用范围

本接口在不同账号类型下的可调用情况：

```json
[
  {
    "小程序": "✔",
    "公众号": "✔",
    "服务号": "✔"
  }
]
```

- ✔：该账号可调用此接口。
- 其他未明确声明的账号类型，如无特殊说明，均不可调用此接口。
