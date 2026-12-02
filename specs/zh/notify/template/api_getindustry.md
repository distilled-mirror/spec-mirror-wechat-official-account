# 获取行业信息

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：getIndustry

本接口可获取账号设置的行业信息。

## 1. 调用方式

### HTTPS 调用

```bash
GET https://api.weixin.qq.com/cgi-bin/template/get_industry?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：7、100-101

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
    "参数名": "primary_industry",
    "类型": "object",
    "说明": "账号设置的主营行业"
  },
  {
    "参数名": "secondary_industry",
    "类型": "object",
    "说明": "账号设置的副营行业"
  }
]
```

### Res.primary_industry `Object Payload`

账号设置的主营行业

```json
[
  {
    "参数名": "first_class",
    "类型": "string",
    "说明": "一级类目"
  },
  {
    "参数名": "second_class",
    "类型": "string",
    "说明": "二级类目"
  }
]
```

### Res.secondary_industry `Object Payload`

账号设置的副营行业

```json
[
  {
    "参数名": "first_class",
    "类型": "string",
    "说明": "一级类目"
  },
  {
    "参数名": "second_class",
    "类型": "string",
    "说明": "二级类目"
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
  "primary_industry": {
    "first_class": "运输与仓储",
    "second_class": "快递"
  },
  "secondary_industry": {
    "first_class": "IT科技",
    "second_class": "互联网|电子商务"
  }
}
```

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
  {
    "错误码": "0",
    "错误描述": "ok",
    "解决方案": "ok"
  }
]
```

## 7. 适用范围

本接口支持「服务号（仅认证）」账号类型调用。其他账号类型如无特殊说明，均不可调用。
