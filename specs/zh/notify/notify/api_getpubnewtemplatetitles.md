# 获取类目下的公共模板

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：getPubNewTemplatetitles

该接口用于获取帐号所属类目下的公共模板，可从中选用模板使用

## 1. 调用方式

### HTTPS 调用

```bash
GET https://api.weixin.qq.com/wxaapi/newtmpl/getpubtemplatetitles?access_token=ACCESS_TOKEN&ids=IDS&start=START&limit=LIMIT
```

### 云调用

- 调用方法：officialAccount.newtmpl.getPubTemplateTitles

- 出入参和 HTTPS 调用相同，调用方式可查看 [云调用](/doc/oplatform/developers/dev/cloudCall.md) 说明文档。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：18、89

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
  },
  {
    "参数名": "ids",
    "类型": "string",
    "必填": "是",
    "说明": "类目 id，多个用逗号隔开"
  },
  {
    "参数名": "start",
    "类型": "number",
    "必填": "是",
    "说明": "用于分页，表示从 start 开始。从 0 开始计数"
  },
  {
    "参数名": "limit",
    "类型": "number",
    "必填": "是",
    "说明": "用于分页，表示拉取 limit 条记录。最大为 30"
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
    "参数名": "errcode",
    "类型": "number",
    "说明": "错误码"
  },
  {
    "参数名": "errmsg",
    "类型": "string",
    "说明": "错误信息"
  },
  {
    "参数名": "count",
    "类型": "number",
    "说明": "模版标题列表总数"
  },
  {
    "参数名": "data",
    "类型": "objarray",
    "说明": "模板标题列表"
  }
]
```

">

### Res.data(Array) `Object Payload`

模板标题列表

```json
[
  {
    "参数名": "tid",
    "类型": "number",
    "说明": "模版标题 id"
  },
  {
    "参数名": "title",
    "类型": "string",
    "说明": "模版标题"
  },
  {
    "参数名": "type",
    "类型": "number",
    "说明": "模版类型，2 为一次性订阅，3 为长期订阅"
  },
  {
    "参数名": "categoryId",
    "类型": "number",
    "说明": "模版所属类目 id"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` bash
https://api.weixin.qq.com/wxaapi/newtmpl/getpubtemplatetitles?access_token=ACCESS_TOKEN&ids="2,616"&start=0&limit=1
```

返回示例

``` json
{
   "errcode": 0,
   "errmsg": "ok",
   "count": 55,
   "data": [
       {
           "tid": 99,
           "title": "付款成功通知",
           "type": 2,
           "categoryId": "616"
       }
   ]
}
```

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
  {
    "错误码": "404",
    "错误描述": "404 not found",
    "解决方案": "请检查调用方法是否有误[get|post]"
  },
  {
    "错误码": "40001",
    "错误描述": "invalid credential  access_token isinvalid or not latest",
    "解决方案": "获取 access_token 时 AppSecret 错误，或者 access_token 无效。请开发者认真比对 AppSecret 的正确性，或查看是否正在为恰当的公众号调用接口"
  },
  {
    "错误码": "200001",
    "错误描述": "系统错误",
    "解决方案": "请稍后再试"
  },
  {
    "错误码": "200016",
    "错误描述": "start 参数错误",
    "解决方案": ""
  },
  {
    "错误码": "200017",
    "错误描述": "limit 参数错误",
    "解决方案": ""
  },
  {
    "错误码": "200018",
    "错误描述": "类目 ids 缺失",
    "解决方案": ""
  },
  {
    "错误码": "200019",
    "错误描述": "类目 ids 不合法",
    "解决方案": ""
  }
]
```

## 7. 适用范围

本接口在不同账号类型下的可调用情况：

```json
[
  {
    "小程序": "✔",
    "公众号": "仅认证",
    "服务号": "仅认证",
    "小游戏": "✔"
  }
]
```

- ✔：该账号可调用此接口。
- 仅认证：表示仅允许企业主体已认证账号调用，未认证或不支持认证的账号无法调用。
- 其他未明确声明的账号类型，如无特殊说明，均不可调用此接口。
