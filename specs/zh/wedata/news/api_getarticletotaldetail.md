# 获取发表内容发表详细数据

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：getarticletotaldetail

本接口用于获取 圈选日期内 所有发表内容的详细数据。
- 返回的数据包括 \[开始日期-结束日期\] 期间（包含区间首尾日期）发表的所有发表内容。
- 统计方式为：每篇发表内容在统计周期内（最大30天），每天产生的指标数据的总和。

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/datacube/getarticletotaldetail?access_token=ACCESS_TOKEN
```

### 云调用

- 调用方法：datacube.getarticletotaldetail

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
    "说明": "日期内文章数据列表"
  },
  {
    "参数名": "is_delay",
    "类型": "boolean",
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
    "说明": "文章发表日期"
  },
  {
    "参数名": "msgid",
    "类型": "string",
    "示例": "2247490098_1",
    "说明": "请注意：这里的msgid实际上是由msg_data_id（消息数据id，这也就是群发/发布接口调用后返回的msg_data_id）和index（消息次序索引）组成， 例如12003_3， 其中12003是msg_data_id，即一次群发/发布的消息数据的id； 3为index，假设该次群发/发布的图文消息共5个文章（因为可能为多图文），3表示5个中的第3个"
  },
  {
    "参数名": "publish_type",
    "类型": "number",
    "示例": "0",
    "说明": "发表类型，0.已通知; 1.未开启通知;"
  },
  {
    "参数名": "detail_list",
    "类型": "objarray",
    "示例": "-",
    "说明": "每篇文章的详细数据"
  },
  {
    "参数名": "title",
    "类型": "string",
    "示例": "-",
    "说明": "文章标题"
  },
  {
    "参数名": "content_url",
    "类型": "string",
    "示例": "-",
    "说明": "文章链接"
  }
]
```

__detail_list">

### Res.list(Array).detail_list `Object Payload`

每篇文章的详细数据

```json
[
  {
    "参数名": "stat_date",
    "类型": "string",
    "示例": "2025-11-01",
    "说明": "统计日期。下面统计数据是 [发表日期-统计日期] （包含区间首尾日期）期间内，所有指标新产生的数据总和"
  },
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
    "参数名": "praise_money",
    "类型": "number",
    "示例": "361",
    "说明": "赞赏金额，单位分"
  },
  {
    "参数名": "read_subscribe_user",
    "类型": "number",
    "示例": "327",
    "说明": "阅读后关注人数"
  },
  {
    "参数名": "read_delivery_rate",
    "类型": "number",
    "示例": "0.0271002",
    "说明": "阅读送达率"
  },
  {
    "参数名": "read_finish_rate",
    "类型": "number",
    "示例": "0.6304348",
    "说明": "阅读完成率"
  },
  {
    "参数名": "read_avg_activetime",
    "类型": "number",
    "示例": "1.0588236",
    "说明": "平均阅读时长，单位(min)"
  },
  {
    "参数名": "read_jump_position",
    "类型": "objarray",
    "示例": "-",
    "说明": "用户跳出位置"
  }
]
```

__detail_list__read_user_source">

### Res.list(Array).detail_list.read_user_source `Object Payload`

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

__detail_list__read_jump_position">

### Res.list(Array).detail_list.read_jump_position `Object Payload`

用户跳出位置

```json
[
  {
    "参数名": "position",
    "类型": "number",
    "示例": "1",
    "说明": "用户跳出位置，1-[0~20%], 2-[20%~40%], 3-[40%~60%], 4-[60%~80%], 5-[80%~100%]。其中position=1表示，用户在文章进度为0~20%的时候跳出，同理position=3表示用户在文章进度为40%~60%的时候跳出"
  },
  {
    "参数名": "rate",
    "类型": "number",
    "示例": "0.5304147",
    "说明": "当前跳出位置所占用户比例"
  }
]
```

## 4. 注意事项

- 数据存储起始时间为2025-11-01，之前日期数据无效。

- 日期范围仅支持查询1天。

- 每篇文章仅统计发表日期起30天内的数据（比如发表于2025-11-01的内容，最多统计到2025-11-30）。

- 如果选择日期内没有发表过文章，返回的数据为空。

- 数据更新可能会有延迟，请以接口返回数据为准。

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
            "msgid": "2247490098_1",
            "publish_type": 0,
            "title": "标题",
            "content_url": "https://...",
            "detail_list": [
                {
                    "stat_date": "2025-11-01",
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
                    "praise_money": 361,
                    "read_subscribe_user": 327,
                    "read_delivery_rate": 0.0271002,
                    "read_finish_rate": 0.6304348,
                    "read_avg_activetime": 1.0588236,
                    "read_jump_position": [
                        {
                            "position": 1,
                            "rate": 0.5304147
                        },
                        {
                            "position": 2,
                            "rate": 0.1023412
                        }
                    ]
                },
                {
                    "stat_date": "2025-11-02",
                    "read_user": 4125,
                    "read_user_source": [
                        {
                            "user_count": 4125,
                            "scene_desc": "全部"
                        },
                        {
                            "user_count": 236,
                            "scene_desc": "公众号消息"
                        }
                    ],
                    "share_user": 366,
                    "zaikan_user": 195,
                    "like_user": 389,
                    "comment_count": 33,
                    "collection_user": 235,
                    "praise_money": 362,
                    "read_subscribe_user": 337,
                    "read_delivery_rate": 0.0271002,
                    "read_finish_rate": 0.6304348,
                    "read_avg_activetime": 1.0588236,
                    "read_jump_position": [
                        {
                            "position": 1,
                            "rate": 0.5304147
                        },
                        {
                            "position": 2,
                            "rate": 0.1023412
                        }
                    ]
                }
            ]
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

![](https://res8.wxqcloud.qq.com.cn/wxdoc/56617deb-b17d-4cf1-bccd-71d2c41ccc76.svg)接口变更日志（1条）
2026 年 03 月 03 日补充文章标题和链接
