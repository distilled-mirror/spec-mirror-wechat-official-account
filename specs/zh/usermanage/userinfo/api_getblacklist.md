# 获取公众号的黑名单列表

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：getBlacklist

本接口用来获取账号的黑名单列表，黑名单列表由一串 OpenID（加密后的微信号，每个用户对每个公众号的OpenID是唯一的）组成。

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/cgi-bin/tags/members/getblacklist?access_token=ACCESS_TOKEN
```

### 云调用

- 调用方法：officialAccount.user.getBlacklist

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
    "参数名": "begin_openid",
    "类型": "string",
    "必填": "否",
    "示例": "OPENID",
    "说明": "起始OpenID，为空时从开头拉取"
  }
]
```

## 3. 返回参数

### 返回体 `Response Payload`

```json
[
  {
    "参数名": "total",
    "类型": "number",
    "说明": "用户总数"
  },
  {
    "参数名": "count",
    "类型": "number",
    "说明": "本次返回的用户数"
  },
  {
    "参数名": "data",
    "类型": "object",
    "说明": "用户数据"
  },
  {
    "参数名": "next_openid",
    "类型": "string",
    "说明": "本次列表后一位openid"
  }
]
```

### Res.data `Object Payload`

用户数据

```json
[
  {
    "参数名": "openid",
    "类型": "array",
    "说明": "openid 列表"
  }
]
```

## 4. 注意事项

1. 每次最多拉取1000个OpenID
2. 通过多次拉取满足需求
3. begin_openid为空时默认从头开始

## 5. 代码示例

### 5.1 获取黑名单

请求示例

``` json
{
  "begin_openid": "OPENID1"
}
```

返回示例

``` json
{
  "total": 23000,
  "count": 1000,
  "data": {
    "openid": [
      "OPENID1",
      "OPENID2"
    ]
  },
  "next_openid": "OPENID1000"
}
```

### 5.2 错误示例

请求示例

``` json
{
  "begin_openid": ""
}
```

返回示例

``` json
{
  "errcode": 40013,
  "errmsg": "invalid appid"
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
    "错误码": "0",
    "错误描述": "ok",
    "解决方案": "成功"
  },
  {
    "错误码": "40001",
    "错误描述": "invalid credential  access_token isinvalid or not latest",
    "解决方案": "获取 access_token 时 AppSecret 错误，或者 access_token 无效。请开发者认真比对 AppSecret 的正确性，或查看是否正在为恰当的公众号调用接口"
  },
  {
    "错误码": "40003",
    "错误描述": "传入非法的openid",
    "解决方案": "检查openid"
  },
  {
    "错误码": "49003",
    "错误描述": "传入的openid不属于此AppID",
    "解决方案": "检查openid"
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
