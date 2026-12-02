# 获取用户增减数据

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：getusersummary

本接口用于获取用户增减数据分析数据

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/datacube/getusersummary?access_token=ACCESS_TOKEN
```

### 云调用

- 调用方法：officialAccount.datacube.getUserSummary

- 出入参和 HTTPS 调用相同，调用方式可查看 [云调用](/doc/oplatform/developers/dev/cloudCall.md) 说明文档。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：2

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
    "示例": "2014-12-02",
    "说明": "起始日期(格式yyyy-MM-dd)"
  },
  {
    "参数名": "end_date",
    "类型": "string",
    "必填": "是",
    "示例": "2014-12-07",
    "说明": "结束日期(最大跨度7天)"
  }
]
```

## 3. 返回参数

### 返回体 `Response Payload`

```json
[
  {
    "参数名": "list",
    "类型": "objarray",
    "说明": "数据列表"
  }
]
```

">

### Res.list(Array) `Object Payload`

数据列表

```json
[
  {
    "参数名": "ref_date",
    "类型": "string",
    "说明": "数据的日期"
  },
  {
    "参数名": "user_source",
    "类型": "number",
    "说明": "用户的渠道，数值代表的含义如下：0代表其他合计、1代表公众号搜索、17代表名片分享、30代表扫描二维码、57代表文章内账号名称、100代表微信广告、161代表他人转载、149代表小程序关注、200代表视频号、201代表直播"
  },
  {
    "参数名": "new_user",
    "类型": "number",
    "说明": "新增的用户数量"
  },
  {
    "参数名": "cancel_user",
    "类型": "number",
    "说明": "取消关注的用户数量，new_user减去cancel_user即为净增用户数量"
  }
]
```

## 4. 注意事项

1. 接口侧数据存储始于2014-12-01
2. 建议开发者自行保存数据
3. 每日8点后获取前一天数据
4. 2020年4月起新增'他人转载'渠道
5. 2020年6月起新增'微信广告'等渠道
6. 2023年6月起支付后关注计入其他合计

## 5. 代码示例

请求示例

``` json
{
  "begin_date": "2014-12-02",
  "end_date": "2014-12-07"
}
```

返回示例

``` json
{
  "list": [
    {
      "ref_date": "2014-12-07",
      "user_source": 0,
      "new_user": 0,
      "cancel_user": 0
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
    "解决方案": "日期跨度超过限制"
  },
  {
    "错误码": "61503",
    "错误描述": "data not ready  please try later",
    "解决方案": "指定日期数据尚未生成"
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
