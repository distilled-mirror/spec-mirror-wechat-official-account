# 获取被动回复概要数据

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：getinterfacesummary

本接口用于获取被动回复概要数据

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/datacube/getinterfacesummary?access_token=ACCESS_TOKEN
```

### 云调用

- 调用方法：officialAccount.datacube.getInterfaceSummary

- 出入参和 HTTPS 调用相同，调用方式可查看 [云调用](/doc/oplatform/developers/dev/cloudCall.md) 说明文档。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：3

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
    "参数名": "begin_date",
    "类型": "string",
    "必填": "是",
    "示例": "2014-12-07",
    "说明": "起始日期(YYYY-MM-DD格式)"
  },
  {
    "参数名": "end_date",
    "类型": "string",
    "必填": "是",
    "示例": "2014-12-07",
    "说明": "结束日期(最大时间跨度30天)"
  }
]
```

## 3. 返回参数

### 返回体 `Response Payload`

```json
[
  {
    "参数名": "list",
    "类型": "object",
    "说明": "数据列表"
  }
]
```

### Res.list `Object Payload`

数据列表

```json
[
  {
    "参数名": "ref_date",
    "类型": "string",
    "说明": "数据的日期"
  },
  {
    "参数名": "callback_count",
    "类型": "number",
    "说明": "通过服务器配置地址获得消息后，被动回复用户消息的次数"
  },
  {
    "参数名": "fail_count",
    "类型": "number",
    "说明": "上述动作的失败次数"
  },
  {
    "参数名": "total_time_cost",
    "类型": "number",
    "说明": "总耗时，除以callback_count即为平均耗时"
  },
  {
    "参数名": "max_time_cost",
    "类型": "number",
    "说明": "最大耗时"
  }
]
```

## 4. 注意事项

1. 仅支持查询2014年12月1日之后的数据
2. 建议每天上午8点后查询前一天的数据
3. 请开发者自行缓存数据降低接口损耗

## 5. 代码示例

请求示例

``` json
{
  "begin_date": "2014-12-07",
  "end_date": "2014-12-07"
}
```

返回示例

``` json
{
  "list": [
    {
      "ref_date": "2014-12-07",
      "callback_count": 36974,
      "fail_count": 67,
      "total_time_cost": 14994291,
      "max_time_cost": 5044
    }
  ]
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
    "错误码": "61500",
    "错误描述": "date format error",
    "解决方案": "日期格式错误"
  },
  {
    "错误码": "61501",
    "错误描述": "date range error",
    "解决方案": "begin_date和end_date差值超过最大跨度"
  },
  {
    "错误码": "61503",
    "错误描述": "data not ready  please try later",
    "解决方案": "数据尚未生成"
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
