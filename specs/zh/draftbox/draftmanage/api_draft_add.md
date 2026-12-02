# 新增草稿

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：draft_add

本接口用于新增常用的素材到草稿箱。

1.上传到草稿箱中的素材被群发或发布后，该素材将从草稿箱中移除。
2.新增草稿也可在公众平台官网-草稿箱中查看和管理。

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/cgi-bin/draft/add?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：11、100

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
    "参数名": "articles",
    "类型": "objarray",
    "必填": "是",
    "说明": "图文素材集合"
  }
]
```

">

### Body.articles(Array) `Object Payload`

图文素材集合

```json
[
  {
    "参数名": "article_type",
    "类型": "string",
    "必填": "否",
    "说明": "文章类型，分别有图文消息（news）、图片消息（newspic），不填默认为图文消息（news）"
  },
  {
    "参数名": "title",
    "类型": "string",
    "必填": "是",
    "说明": "标题，总长度不超过32个字。注意不要使用Unicode转义格式。系统会自动处理编码问题。即，不要输入\"\\u4f5c\\u8005\\u540d\"这种表达，直接传字符串即可。"
  },
  {
    "参数名": "author",
    "类型": "string",
    "必填": "否",
    "说明": "作者，总长度不超过16个字。注意不要使用Unicode转义格式。系统会自动处理编码问题。即，不要输入\"\\u4f5c\\u8005\\u540d\"这种表达，直接传字符串即可。"
  },
  {
    "参数名": "digest",
    "类型": "string",
    "必填": "否",
    "说明": "图文消息的摘要，总长度不超过120个字。仅有单图文消息才有摘要，多图文此处为空。如果本字段为没有填写，则默认抓取正文前54个字。"
  },
  {
    "参数名": "content",
    "类型": "string",
    "必填": "是",
    "说明": "图文消息的具体内容，支持HTML标签，必须少于2万字符，小于1M，且此处会去除JS,涉及图片url必须来源 \"上传图文消息内的图片获取URL\"接口获取。外部图片url将被过滤。 图片消息则仅支持纯文本和部分特殊功能标签如商品，商品个数不可超过50个"
  },
  {
    "参数名": "content_source_url",
    "类型": "string",
    "必填": "否",
    "说明": "图文消息的原文地址，大小不可超过1 kb，即点击“阅读原文”后的URL"
  },
  {
    "参数名": "thumb_media_id",
    "类型": "string",
    "必填": "否",
    "说明": "article_type为图文消息（news）时必填，图文消息的封面图片素材id（必须是永久MediaID）"
  },
  {
    "参数名": "need_open_comment",
    "类型": "number",
    "必填": "否",
    "说明": "是否打开评论，0不打开(默认)，1打开"
  },
  {
    "参数名": "only_fans_can_comment",
    "类型": "number",
    "必填": "否",
    "说明": "是否粉丝才可评论，0所有人可评论(默认)，1粉丝才可评论"
  },
  {
    "参数名": "image_info",
    "类型": "object",
    "必填": "是",
    "说明": "图片消息里的图片相关信息，图片数量最多为20张，首张图片即为封面图"
  },
  {
    "参数名": "cover_info",
    "类型": "object",
    "必填": "否",
    "说明": "封面信息，图文消息（news）和图片消息（newspic）均适用"
  },
  {
    "参数名": "product_info",
    "类型": "object",
    "必填": "否",
    "说明": "商品信息"
  }
]
```

__image_info">

### Body.articles(Array).image_info `Object Payload`

图片消息里的图片相关信息，图片数量最多为20张，首张图片即为封面图

```json
[
  {
    "参数名": "image_list",
    "类型": "objarray",
    "必填": "是",
    "说明": "图片列表"
  }
]
```

__image_info__image_list">

### Body.articles(Array).image_info.image_list `Object Payload`

图片列表

```json
[
  {
    "参数名": "image_media_id",
    "类型": "string",
    "必填": "是",
    "说明": "图片消息里的图片素材id（必须是永久MediaID）"
  }
]
```

__cover_info">

### Body.articles(Array).cover_info `Object Payload`

封面信息，图文消息（news）和图片消息（newspic）均适用

```json
[
  {
    "参数名": "crop_percent_list",
    "类型": "objarray",
    "必填": "否",
    "说明": "封面裁剪信息。以图片左上角（0,0）、右下角（1,1）建立平面坐标系，裁剪区域左上角坐标填入 x1、y1，右下角坐标填入 x2、y2"
  }
]
```

__cover_info__crop_percent_list">

### Body.articles(Array).cover_info.crop_percent_list `Object Payload`

封面裁剪信息。以图片左上角（0,0）、右下角（1,1）建立平面坐标系，裁剪区域左上角坐标填入 x1、y1，右下角坐标填入 x2、y2

```json
[
  {
    "参数名": "ratio",
    "类型": "string",
    "必填": "否",
    "说明": "裁剪比例。图文消息（news）仅支持“2.35_1”“1_1”；图片消息（newspic）支持“1_1”“16_9”“2.35_1”"
  },
  {
    "参数名": "x1",
    "类型": "string",
    "必填": "否",
    "说明": "裁剪区域左上角的横坐标"
  },
  {
    "参数名": "y1",
    "类型": "string",
    "必填": "否",
    "说明": "裁剪区域左上角的纵坐标"
  },
  {
    "参数名": "x2",
    "类型": "string",
    "必填": "否",
    "说明": "裁剪区域右下角的横坐标"
  },
  {
    "参数名": "y2",
    "类型": "string",
    "必填": "否",
    "说明": "裁剪区域右下角的纵坐标"
  }
]
```

__product_info">

### Body.articles(Array).product_info `Object Payload`

商品信息

```json
[
  {
    "参数名": "footer_product_info",
    "类型": "object",
    "必填": "否",
    "说明": "文末插入商品相关信息"
  }
]
```

__product_info__footer_product_info">

### Body.articles(Array).product_info.footer_product_info `Object Payload`

文末插入商品相关信息

```json
[
  {
    "参数名": "product_key",
    "类型": "string",
    "必填": "否",
    "说明": "商品key"
  }
]
```

## 3. 返回参数

### 返回体 `Response Payload`

```json
[
  {
    "参数名": "media_id",
    "类型": "string",
    "说明": "上传后的获取标志(不超过128字符)"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
    "articles": [
        // 图文消息结构
        {
            "article_type":"news",
            "title":TITLE,
            "author":"麦多多",// 请将 \uXXXX 格式的编码转换为实际字符后再输入。
            "digest":DIGEST,
            "content":CONTENT,
            "content_source_url":CONTENT_SOURCE_URL,
            "thumb_media_id":"R7Ifp6ogGOmtr3u-l6KIJfD6AX2foQ7Ktp4flZtYJbtO2H-Tmfg4xO0sl9mh9ByJ",
            "need_open_comment":0,
            "only_fans_can_comment":0,
            "cover_info":{
                "crop_percent_list":[
                    {
                        "ratio":"2.35_1",
                        "x1":"0.1945",
                        "y1":"0",
                        "x2":"1",
                        "y2":"0.5236"
                    },
                    {
                        "ratio":"1_1",
                        "x1":"0",
                        "y1":"0",
                        "x2":"1",
                        "y2":"1"
                    }
                ]
            }
        },
        // 图片消息结构
        {
            "article_type":"newspic",
            "title":TITLE,
            "content":CONTENT,
            "need_open_comment":0,
            "only_fans_can_comment":0,
            "image_info":{
                "image_list":[
                    {
                        "image_media_id":IMAGE_MEDIA_ID
                    }
                ]
            },
            "cover_info":{
                "crop_percent_list":[
                    {
                        "ratio":"1_1",
                        "x1":"0.166454",
                        "y1":"0",
                        "x2":"0.833545",
                        "y2":"1"
                    }
                    // 如有其他比例的裁剪需求，可继续在此处填写
                ]
            },
            "product_info": {
                "footer_product_info": {
                    "product_key":PRODUCT_KEY
                }
            }
        }
    ]
}
```

返回示例

``` json
{
  "media_id": "MEDIA_ID"
}
```

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
  {
    "错误码": "53404",
    "错误描述": "账号已被限制带货能力",
    "解决方案": "请删除商品后重试"
  },
  {
    "错误码": "53405",
    "错误描述": "插入商品信息有误",
    "解决方案": "检查参数及商品状态"
  },
  {
    "错误码": "53406",
    "错误描述": "请先开通带货能力",
    "解决方案": ""
  }
]
```

## 7. 适用范围

本接口在不同账号类型下的可调用情况：

```json
[
  {
    "公众号": "✔",
    "服务号": "✔"
  }
]
```

- ✔：该账号可调用此接口。
- 其他未明确声明的账号类型，如无特殊说明，均不可调用此接口。

![](https://res8.wxqcloud.qq.com.cn/wxdoc/56617deb-b17d-4cf1-bccd-71d2c41ccc76.svg)接口变更日志（3条）
2026 年 07 月 14 日api摘要长度限制对齐mp端120字
2025 年 12 月 19 日更新  `title` 、 `author` 、 `digest` 、 `content` 、 `content_source_url`  字段描述
2025 年 11 月 26 日更新  `author`  字段描述，文档描述优化
