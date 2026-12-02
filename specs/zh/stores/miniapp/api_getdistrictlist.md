# 获取省市区信息

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：getdistrictlist

本接口用于获取省市区信息

## 1. 调用方式

### HTTPS 调用

```bash
GET https://api.weixin.qq.com/wxa/get_district?access_token=ACCESS_TOKEN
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

无

## 3. 返回参数

### 返回体 `Response Payload`

```json
[
  {
    "参数名": "status",
    "类型": "number",
    "说明": "状态码"
  },
  {
    "参数名": "message",
    "类型": "string",
    "说明": "状态描述"
  },
  {
    "参数名": "data_version",
    "类型": "string",
    "说明": "数据版本"
  },
  {
    "参数名": "result",
    "类型": "objarray",
    "说明": "数据内容，此数组是二维数组，分别代表省市区的信息"
  }
]
```

">

### Res.result(Array) `Object Payload`

数据内容，此数组是二维数组，分别代表省市区的信息

```json
[
  {
    "参数名": "id",
    "类型": "string",
    "说明": "区域id，也叫做 districtid"
  },
  {
    "参数名": "name",
    "类型": "string",
    "说明": "省市区简要名称"
  },
  {
    "参数名": "fullname",
    "类型": "string",
    "说明": "省市区完整名称"
  },
  {
    "参数名": "pinyin",
    "类型": "array",
    "说明": "省市区拼音列表"
  },
  {
    "参数名": "location",
    "类型": "object",
    "说明": "坐标"
  },
  {
    "参数名": "cidx",
    "类型": "numarray",
    "说明": "下属地区所有id，可通过此id获取下属地区"
  }
]
```

__location">

### Res.result(Array).location `Object Payload`

坐标

```json
[
  {
    "参数名": "lat",
    "类型": "string",
    "说明": "纬度坐标"
  },
  {
    "参数名": "lng",
    "类型": "string",
    "说明": "经度坐标"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{}
```

返回示例

``` json
{
"status": 0,
"message": "query ok",
"data_version": "20170510",
"result": [
    [{
      "id": "440000",
      "name": "广东",
      "fullname": "广东省",
      "pinyin": [ "guang", "dong"],
      "location": {
        "lat": 23.13171,
        "lng": 113.26627
      },
      "cidx": [246,266]
    }],
    [{
      "id": "440100",
      "name": "广州",
      "fullname": "广州市",
      "pinyin": [ "guang","zhou" ],
      "location": {
        "lat": 23.12908,
        "lng": 113.26436
      },
      "cidx": [1667,1677]
    }],
    [{
      "id": "440105",
      "fullname": "海珠区",
      "location": {
        "lat": 23.08331,
        "lng": 113.3172
      }
    },{
      "id": "440106",
      "fullname": "天河区",
      "location": {
        "lat": 23.12463,
        "lng": 113.36199
      }
    }]
  ]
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
