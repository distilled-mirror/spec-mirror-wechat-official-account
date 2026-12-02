# 获取关注用户列表

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：getFans

本接口用来获取账号的关注者列表，关注者列表由一串OpenID（加密后的微信号，每个用户对每个公众号的OpenID是唯一的）组成。

## 1. 调用方式

### HTTPS 调用

```bash
GET https://api.weixin.qq.com/cgi-bin/user/get?access_token=ACCESS_TOKEN&next_openid=OPENID
```

### 云调用

- 调用方法：officialAccount.user.getList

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
    "示例": "ACCESS_TOKEN",
    "说明": "接口调用凭证，可使用 [access_token](/doc/service/api/base/api_getaccesstoken)、[authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.md)"
  },
  {
    "参数名": "next_openid",
    "类型": "string",
    "必填": "否",
    "示例": "OPENID",
    "说明": "上一批列表的最后一个OPENID，不填默认从头开始拉取"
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
    "参数名": "total",
    "类型": "number",
    "说明": "关注该公众账号的总用户数"
  },
  {
    "参数名": "count",
    "类型": "number",
    "说明": "拉取的OPENID个数，最大值为10000"
  },
  {
    "参数名": "data",
    "类型": "object",
    "说明": "列表数据，OPENID的列表"
  },
  {
    "参数名": "next_openid",
    "类型": "string",
    "说明": "拉取列表后一个用户的OPENID"
  }
]
```

### Res.data `Object Payload`

列表数据，OPENID的列表

```json
[
  {
    "参数名": "openid",
    "类型": "array",
    "说明": "用户唯一ID"
  }
]
```

## 4. 注意事项

1. 一次拉取调用最多拉取10000个关注者的OpenID，可以通过多次拉取的方式来满足需求。
2. 最后一次返回时next_openid可能为空表示列表结束。

## 5. 代码示例

### 5.1 首次拉取关注者列表

请求示例

``` bash
https://api.weixin.qq.com/cgi-bin/user/get?access_token=ACCESS_TOKEN
```

返回示例

``` json
{
  "total":23000,
  "count":10000,
  "data":{"
     openid":[
        "OPENID1",
        "OPENID2",
        ...,
        "OPENID10000"
     ]
   },
   "next_openid":"OPENID10000"
}
```

### 5.2 分页拉取中间批次

请求示例

``` bash
https://api.weixin.qq.com/cgi-bin/user/get?access_token=ACCESS_TOKEN&next_openid=NEXT_OPENID1
```

返回示例

``` json
{
   "total":23000,
   "count":10000,
   "data":{
     "openid":[
       "OPENID10001",
       "OPENID10002",
       ...,
       "OPENID20000"
     ]
   },
   "next_openid":"OPENID20000"
}
```

### 5.3 最后一次分页拉取

请求示例

``` bash
https://api.weixin.qq.com/cgi-bin/user/get?access_token=ACCESS_TOKEN&next_openid=NEXT_OPENID2
```

返回示例

``` json
{
   "total":23000,
   "count":3000,
   "data":{"
       "openid":[
         "OPENID20001",
         "OPENID20002",
         "...",
         "OPENID23000"
       ]
   },
   "next_openid":""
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
    "错误码": "40003",
    "错误描述": "invalid openid",
    "解决方案": "不合法的 OpenID ，请开发者确认 OpenID （该用户）是否已关注公众号，或是否是其他公众号的 OpenID"
  },
  {
    "错误码": "40013",
    "错误描述": "invalid appid",
    "解决方案": "无效的AppID"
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
    "错误码": "45009",
    "错误描述": "reach max api daily quota limit",
    "解决方案": "超出接口每日调用限制"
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
    "错误码": "61004",
    "错误描述": "access clientip is not registered",
    "解决方案": "第三方平台出口IP未设置"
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
  },
  {
    "错误码": "268487002",
    "错误描述": "system busy, please try later",
    "解决方案": "系统繁忙，请稍后再试"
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
