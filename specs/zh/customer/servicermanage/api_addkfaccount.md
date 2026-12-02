# 添加客服账号

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：addkfaccount

本接口用于为公众号、小程序添加客服账号，每个账号最多添加100个客服账号

如账号为公众号，则必须先在公众平台官网为公众号设置微信号后才能使用该能力。

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/customservice/kfaccount/add?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：1、6、19、100-101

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
    "参数名": "kf_account",
    "类型": "string",
    "必填": "是",
    "示例": "test1@test",
    "说明": "完整客服账号，格式为：账号前缀@公众号微信号，账号前缀最多10个字符，必须是英文、数字字符或者下划线，后缀为公众号微信号，长度不超过30个字符"
  },
  {
    "参数名": "nickname",
    "类型": "string",
    "必填": "是",
    "示例": "客服1",
    "说明": "客服昵称，最长16个字"
  },
  {
    "参数名": "business_id",
    "类型": "string",
    "必填": "否",
    "示例": "-",
    "说明": "客服子商户的business_id，对于普通账号客服不需要填business_id"
  }
]
```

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
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
  "kf_account" : "test1@test",
  "nickname" : "客服1"
}
```

返回示例

``` json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
  {
    "错误码": "0",
    "错误描述": "ok或者in a normal state",
    "解决方案": "ok是指从不正常变成正常 in a normal state是指本来就正常"
  },
  {
    "错误码": "40003",
    "错误描述": "非法的openid",
    "解决方案": ""
  },
  {
    "错误码": "40005",
    "错误描述": "不支持的媒体类型",
    "解决方案": ""
  },
  {
    "错误码": "40009",
    "错误描述": "媒体文件长度不合法",
    "解决方案": ""
  },
  {
    "错误码": "65400",
    "错误描述": "please enable new custom service or wait for a while if you have enabled",
    "解决方案": "API不可用，即没有开通/升级到新客服功能"
  },
  {
    "错误码": "65401",
    "错误描述": "无效客服账号",
    "解决方案": ""
  },
  {
    "错误码": "65402",
    "错误描述": "客服账号尚未绑定微信号，不能投入使用",
    "解决方案": ""
  },
  {
    "错误码": "65403",
    "错误描述": "illegal nickname",
    "解决方案": "客服昵称不合法"
  },
  {
    "错误码": "65404",
    "错误描述": "illegal custom service account",
    "解决方案": "客服账号不合法"
  },
  {
    "错误码": "65405",
    "错误描述": "custom service account number reach limit",
    "解决方案": "账号数目已达到上限，不能继续添加"
  },
  {
    "错误码": "65406",
    "错误描述": "custom service account exists",
    "解决方案": "已经存在的客服账号"
  },
  {
    "错误码": "65407",
    "错误描述": "邀请对象已经是该小程序客服",
    "解决方案": ""
  },
  {
    "错误码": "65408",
    "错误描述": "本小程序已经有一个邀请给该微信",
    "解决方案": ""
  },
  {
    "错误码": "65409",
    "错误描述": "无效的微信号",
    "解决方案": ""
  },
  {
    "错误码": "65410",
    "错误描述": "邀请对象绑定小程序客服数达到上限",
    "解决方案": ""
  },
  {
    "错误码": "65411",
    "错误描述": "该账号已经有一个等待确认的邀请，不能重复邀请",
    "解决方案": ""
  },
  {
    "错误码": "65412",
    "错误描述": "该账号已经绑定微信号，不能进行邀请",
    "解决方案": ""
  },
  {
    "错误码": "65413",
    "错误描述": "不存在对应用户的会话信息",
    "解决方案": ""
  },
  {
    "错误码": "65414",
    "错误描述": "客户正在被其他客服接待",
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
