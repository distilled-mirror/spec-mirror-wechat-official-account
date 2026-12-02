# 在地图中创建门店

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：createnewpoid

本接口用于在腾讯地图中创建门店

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/wxa/create_map_poi?access_token=ACCESS_TOKEN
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
    "参数名": "name",
    "类型": "string",
    "必填": "是",
    "说明": "名字"
  },
  {
    "参数名": "longitude",
    "类型": "string",
    "必填": "是",
    "说明": "经度"
  },
  {
    "参数名": "latitude",
    "类型": "string",
    "必填": "是",
    "说明": "纬度"
  },
  {
    "参数名": "province",
    "类型": "string",
    "必填": "是",
    "说明": "省份"
  },
  {
    "参数名": "city",
    "类型": "string",
    "必填": "是",
    "说明": "城市"
  },
  {
    "参数名": "district",
    "类型": "string",
    "必填": "是",
    "说明": "区"
  },
  {
    "参数名": "address",
    "类型": "string",
    "必填": "是",
    "说明": "详细地址"
  },
  {
    "参数名": "category",
    "类型": "string",
    "必填": "是",
    "说明": "类目，比如美食:中餐厅"
  },
  {
    "参数名": "telephone",
    "类型": "string",
    "必填": "是",
    "说明": "电话，可多个，使用英文分号间隔 010-6666666-111;   010-6666666; 010- 6666666-222"
  },
  {
    "参数名": "photo",
    "类型": "string",
    "必填": "是",
    "说明": "门店图片url"
  },
  {
    "参数名": "license",
    "类型": "string",
    "必填": "是",
    "说明": "营业执照url"
  },
  {
    "参数名": "introduct",
    "类型": "string",
    "必填": "是",
    "说明": "介绍"
  },
  {
    "参数名": "districtid",
    "类型": "string",
    "必填": "是",
    "说明": "腾讯地图拉取省市区信息接口返回的id"
  },
  {
    "参数名": "poi_id",
    "类型": "string",
    "必填": "是",
    "说明": "如果是迁移门店， 必须填 poi_id字段"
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
    "说明": "数据"
  }
]
```

### Res.data `Object Payload`

数据

```json
[
  {
    "参数名": "base_id",
    "类型": "number",
    "说明": "审核单id"
  },
  {
    "参数名": "rich_id",
    "类型": "number",
    "说明": "-"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
  "name": "hardenzhang",
  "longitude": "113.323753357",
  "latitude": "23.0974903107",
  "province": "广东省",
  "city": "广州市",
  "district": "海珠区",
  "address": "TIT",
  "category": "类目1:类目2",
  "telephone": "12345678901",
  "photo": "http://mmbiz.qpic.cn/mmbiz_png/tW66AWE2K6ECFPcyAcIZTG8RlcR0sAqBibOm8gao5xOoLfIic9ZJ6MADAktGPxZI7MZLcadZUT36b14NJ2cHRHA/0?wx_fmt=png",
  "license": "http://mmbiz.qpic.cn/mmbiz_png/tW66AWE2K6ECFPcyAcIZTG8RlcR0sAqBibOm8gao5xOoLfIic9ZJ6MADAktGPxZI7MZLcadZUT36b14NJ2cHRHA/0?wx_fmt=png",
  "introduct": "test",
  "districtid": "440105",
}
```

返回示例

``` json
{
  "error": null, //指出错误原因
  "data": {
    "base_id": 42160,
    "rich_id": 42010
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
