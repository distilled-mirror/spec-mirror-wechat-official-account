# 创建标签

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：createTag

本接口用于创建公众号标签。

开发者可以使用用户标签管理的相关接口，实现对公众号的标签进行创建、查询、修改、删除等操作，也可以对用户进行打标签、取消标签等操作。

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/cgi-bin/tags/create?access_token=ACCESS_TOKEN
```

### 云调用

- 调用方法：officialAccount.tags.create

- 出入参和 HTTPS 调用相同，调用方式可查看 [云调用](/doc/oplatform/developers/dev/cloudCall.md) 说明文档。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：2、100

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
    "参数名": "tag",
    "类型": "object",
    "必填": "是",
    "说明": "标签信息"
  }
]
```

### Body.tag `Object Payload`

标签信息

```json
[
  {
    "参数名": "name",
    "类型": "string",
    "必填": "是",
    "说明": "标签名（30个字符以内）"
  }
]
```

## 3. 返回参数

### 返回体 `Response Payload`

```json
[
  {
    "参数名": "tag",
    "类型": "object",
    "说明": "标签信息"
  }
]
```

### Res.tag `Object Payload`

标签信息

```json
[
  {
    "参数名": "id",
    "类型": "number",
    "说明": "标签ID"
  },
  {
    "参数名": "name",
    "类型": "string",
    "说明": "标签名"
  }
]
```

## 4. 注意事项

一个公众号最多可以创建100个标签

## 5. 代码示例

请求示例

``` json
{
  "tag": {
    "name": "广东"
  }
}
```

返回示例

``` json
{
  "tag": {
    "id": 134,
    "name": "广东"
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
    "解决方案": "access_token 无效或不为最新获取的 access_token，请开发者确认access_token的有效性"
  },
  {
    "错误码": "41001",
    "错误描述": "access_token missing",
    "解决方案": "缺少 access_token 参数"
  },
  {
    "错误码": "42001",
    "错误描述": "access_token expired",
    "解决方案": "access_token 超时，请检查 access_token 的有效期，请参考基础支持 - 获取 access_token 中，对 access_token 的详细机制说明"
  },
  {
    "错误码": "44002",
    "错误描述": "empty post data",
    "解决方案": "传递的参数为空"
  },
  {
    "错误码": "45009",
    "错误描述": "reach max api daily quota limit",
    "解决方案": "超出接口每日调用限制"
  },
  {
    "错误码": "45056",
    "错误描述": "标签数超限",
    "解决方案": "适当删减标签"
  },
  {
    "错误码": "45157",
    "错误描述": "标签名非法",
    "解决方案": "检查标签名"
  },
  {
    "错误码": "45158",
    "错误描述": "标签名超长",
    "解决方案": "检查标签名"
  },
  {
    "错误码": "47001",
    "错误描述": "post data format error",
    "解决方案": "参数格式错误"
  },
  {
    "错误码": "48001",
    "错误描述": "api unauthorized",
    "解决方案": "api 功能未授权，请确认公众号/服务号已获得该接口，可以在「公众平台官网 - 开发者中心页」中查看接口权限"
  },
  {
    "错误码": "50002",
    "错误描述": "user limited",
    "解决方案": "用户受限，可能是用户帐号被冻结或注销"
  },
  {
    "错误码": "61007",
    "错误描述": "api is unauthorized to component",
    "解决方案": "尚未将对应的权限集授权给第三方平台"
  },
  {
    "错误码": "61016",
    "错误描述": "function category of API need be confirmed by component",
    "解决方案": ""
  }
]
```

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
