# 获取发表内容概况总数据

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：getbizsummary

本接口用于获取圈选日期内，该账号下发表内容汇总的概览数据。
- 统计方式为：\[开始日期-结束日期\] 期间内（包含开始日期和结束日期），每天发表内容的指标的概览数据。

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/datacube/getbizsummary?access_token=ACCESS_TOKEN
```

### 云调用

- 调用方法：datacube.getbizsummary

- 出入参和 HTTPS 调用相同，调用方式可查看 [云调用](/doc/oplatform/developers/dev/cloudCall.md) 说明文档。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：7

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
    "参数名": "begin_date",
    "类型": "string",
    "必填": "是",
    "示例": "2025-11-01",
    "说明": "起始日期(YYYY-MM-DD)"
  },
  {
    "参数名": "end_date",
    "类型": "string",
    "必填": "是",
    "示例": "2025-11-01",
    "说明": "结束日期(最大值为昨日)"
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
    "示例": "-",
    "说明": "日期内文章数据列表"
  },
  {
    "参数名": "is_delay",
    "类型": "boolean",
    "示例": "false",
    "说明": "数据是否有延迟，is_delay=false表示数据是最新的"
  }
]
```

">

### Res.list(Array) `Object Payload`

日期内文章数据列表

```json
[
  {
    "参数名": "ref_date",
    "类型": "string",
    "示例": "2025-11-01",
    "说明": "统计日期"
  },
  {
    "参数名": "detail",
    "类型": "object",
    "示例": "-",
    "说明": "每篇文章的详细数据"
  }
]
```

__detail">

### Res.list(Array).detail `Object Payload`

每篇文章的详细数据

```json
[
  {
    "参数名": "read_user",
    "类型": "number",
    "示例": "4123",
    "说明": "阅读人数（即read_user_source里面来源为全部的阅读人数）"
  },
  {
    "参数名": "read_user_source",
    "类型": "objarray",
    "示例": "",
    "说明": "阅读数据（包含来源）"
  },
  {
    "参数名": "share_user",
    "类型": "number",
    "示例": "366",
    "说明": "分享人数"
  },
  {
    "参数名": "zaikan_user",
    "类型": "number",
    "示例": "191",
    "说明": "爱心赞人数"
  },
  {
    "参数名": "like_user",
    "类型": "number",
    "示例": "386",
    "说明": "拇指赞人数"
  },
  {
    "参数名": "comment_count",
    "类型": "number",
    "示例": "33",
    "说明": "留言条数"
  },
  {
    "参数名": "collection_user",
    "类型": "number",
    "示例": "233",
    "说明": "微信收藏人数"
  },
  {
    "参数名": "redirect_ori_page_user",
    "类型": "number",
    "示例": "369",
    "说明": "跳转原文人数"
  },
  {
    "参数名": "send_page_count",
    "类型": "number",
    "示例": "512",
    "说明": "发布篇数"
  }
]
```

__detail__read_user_source">

### Res.list(Array).detail.read_user_source `Object Payload`

阅读数据（包含来源）

```json
[
  {
    "参数名": "user_count",
    "类型": "number",
    "示例": "4123",
    "说明": "阅读人数"
  },
  {
    "参数名": "scene_desc",
    "类型": "string",
    "示例": "全部",
    "说明": "阅读场景来源。包含如下场景：\n全部、公众号消息、聊天会话、朋友圈、公众号主页、其他、推荐、搜一搜"
  }
]
```

## 4. 注意事项

- 数据存储起始时间为2025-11-01，之前日期数据无效。

- 查询日期范围的长度最长支持查询30天。

-  数据可能存在延迟，请以接口返回数据为准。

- 建议在次日8点后请求前1天数据。

## 5. 代码示例

请求示例

```json
{
    "begin_date": "2025-11-01",
    "end_date": "2025-11-01"
}
```

返回示例

```json
{
    "list": [
        {
            "ref_date": "2025-11-01",
            "detail": {
                "read_user": 4123,
                "read_user_source": [
                     {
                        "user_count": 4123,
                        "scene_desc": "全部"
                    },
                    {
                        "user_count": 234,
                        "scene_desc": "公众号消息"
                    }
                ],
                "share_user": 366,
                "zaikan_user": 191,
                "like_user": 386,
                "comment_count": 33,
                "collection_user": 233,
                "redirect_ori_page_user": 369,
                "send_page_count": 512
            }
        }
    ],
    "is_delay": "false"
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
    "错误描述": "invalid credential  access_token isinvalid or not latest",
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
    "解决方案": "日期范围超过接口限制"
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
