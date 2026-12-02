# 拉取门店小程序类目

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：getwxastorecatelist

本接口用于获取门店小程序的一级和二级类目信息。返回数据包含类目层级关系及资质要求

## 1. 调用方式

### HTTPS 调用

```bash
GET https://api.weixin.qq.com/wxa/get_merchant_category?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：8-10、13、37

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
    "说明": "错误描述"
  },
  {
    "参数名": "data",
    "类型": "object",
    "说明": "数据"
  }
]
```

### Res.data `Object Payload`

数据

```json
[
  {
    "参数名": "all_category_info",
    "类型": "object",
    "说明": "类目信息"
  }
]
```

### Res.data.all_category_info `Object Payload`

类目信息

```json
[
  {
    "参数名": "categories",
    "类型": "objarray",
    "说明": "类目列表"
  }
]
```

">

### Res.data.all_category_info.categories(Array) `Object Payload`

类目列表

```json
[
  {
    "参数名": "id",
    "类型": "number",
    "说明": "类目id"
  },
  {
    "参数名": "level",
    "类型": "number",
    "说明": "类目的级别，一级或者二级类目"
  },
  {
    "参数名": "sensitive_type",
    "类型": "number",
    "说明": "0或者1， 0表示不用特殊处理 1表示创建该类目的门店小程序时，需要添加相关证件"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{}
```

返回示例

``` json
{
    "errcode": 0,
    "errmsg": "ok",
    "data": {
        "all_category_info": {
            "categories": [
                {
                    "id": 0,
                    "name": "root",
                    "level": 0,
                    "children": [
                        269,
                        278
                    ]
                },
                {
                    "id": 278,
                    "name": "购物",
                    "level": 1,
                    "father": 0,
                    "children": [
                        279,
                        280
                    ]
                },
                {
                    "id": 280,
                    "name": "便利店",
                    "level": 2,
                    "father": 278,
                    "children": [],
                    "qualify": {
                        "exter_list": [
                            {
                                "inner_list": [
                                    {
                                        "name": "若涉及食品，请提供《食品经营许可证》或《卫生许可证》"
                                    }
                                ]
                            }
                        ]
                    },
                    "scene": 3,
                    "sensitive_type": 1
                }
            ]
        }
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
    "解决方案": "获取 access_token 时 AppSecret 错误，或者 access_token 无效。请开发者认真比对 AppSecret 的正确性，或查看是否正在为恰当的公众号调用接口"
  }
]
```

## 7. 适用范围

本接口在不同账号类型下的可调用情况：

```json
[
  {
    "小程序": "✔",
    "公众号": "✔",
    "服务号": "✔"
  }
]
```

- ✔：该账号可调用此接口。
- 其他未明确声明的账号类型，如无特殊说明，均不可调用此接口。
