# 获取标签下粉丝列表

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：getTagFans

本接口用于获取标签下粉丝列表。

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/cgi-bin/user/tag/get?access_token=ACCESS_TOKEN
```

### 云调用

- 调用方法：officialAccount.tags.getUsers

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
  }
]
```

### 请求体 `Request Payload`

```json
[
  {
    "参数名": "tagid",
    "类型": "number",
    "必填": "否",
    "说明": "标签 ID"
  },
  {
    "参数名": "next_openid",
    "类型": "string",
    "必填": "否",
    "说明": "第一个拉取的OPENID，不填默认从头开始拉取"
  }
]
```

## 3. 返回参数

### 返回体 `Response Payload`

```json
[
  {
    "参数名": "count",
    "类型": "number",
    "说明": "本次获取的粉丝数量"
  },
  {
    "参数名": "data",
    "类型": "object",
    "说明": "标签下粉丝数据"
  },
  {
    "参数名": "next_openid",
    "类型": "string",
    "说明": "拉取列表最后一个用户的openid"
  }
]
```

### Res.data `Object Payload`

标签下粉丝数据

```json
[
  {
    "参数名": "openid",
    "类型": "array",
    "说明": "粉丝 openid 列表"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{   
  "tagid" : 134,   
  "next_openid":""
} 
```

返回示例

``` json
{  
    "count":2,
    "data":{
      "openid":[  
        "ocYxcuAEy30bX0NXmGn4ypqx3tI0",    
        "ocYxcuBt0mRugKZ7tGAHPnUaOW7Y"
      ]  
    },  
    "next_openid":"ocYxcuBt0mRugKZ7tGAHPnUaOW7Y"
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
    "错误码": "40003",
    "错误描述": "invalid openid",
    "解决方案": "不合法的 OpenID ，请开发者确认 OpenID （该用户）是否已关注公众号，或是否是其他公众号的 OpenID"
  },
  {
    "错误码": "45159",
    "错误描述": "invalid tag id",
    "解决方案": "非法的tag_id"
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
