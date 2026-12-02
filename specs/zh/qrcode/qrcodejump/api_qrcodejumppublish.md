# 发布已设置的二维码规则

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：qrcodeJumpPublish

需要先调接口[添加二维码规则](api_qrcodejumpadd)，然后调用本接口将二维码规则发布生效，发布后用户扫码命中该规则的二维码时将跳转到正式版小程序指定的页面

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/cgi-bin/wxopen/qrcodejumppublish?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：3、18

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
    "参数名": "prefix",
    "类型": "string",
    "必填": "是",
    "说明": "二维码规则。如果是服务号，则是服务号的带参的二维码url。"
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
    "说明": "错误信息"
  }
]
```

## 4. 注意事项

### 调用说明

- 该接口适用于发布“扫普通二维码打开小程序”已设置的二维码规则，也适用于发布“扫服务号二维码打开小程序”已设置的二维码规则。
- 报错85074：

  1、检查小程序是否已发布代码，可调用[查询小程序版本信息](/doc/oplatform/openApi/miniprogram-management/code-management/api_getversioninfo.md)接口确认是否已有线上版本，没有线上版本就去[发布](/doc/oplatform/openApi/miniprogram-management/code-management/api_release.md)。

  2、检查小程序是否已暂停服务，可调用[查询小程序服务状态](/doc/oplatform/openApi/miniprogram-management/code-management/api_getvisitstatus.md)接口确认小程序当前的服务状态，如返回已暂停服务，调用[设置小程序服务状态](/doc/oplatform/openApi/miniprogram-management/code-management/api_setvisitstatus.md)接口可以开启小程序的服务，恢复服务后再重新发布二维码规则

### 服务号调用说明

- 服务商要调用这个接口，必须要先获得服务号需将权限集 id 为3的[权限集](/doc/oplatform/Third-party_Platforms/2.0/product/offical_account_authority.md)授权给服务商，否则会出现61007的报错。[排错指南](/doc/oplatform/Third-party_Platforms/2.0/troubleshooting/third_party_authority_instructions_troubleshooting.md)
- 服务号要先关联小程序才可以调用该接口。如果服务号尚未关联小程序，可以通过关联小程序([linkMiniprogram](/doc/oplatform/openApi/ams/percentage/api_getshareratio.md))的接口，或在“公众号管理[后台](https://mp.weixin.qq.com/)—广告与服务—小程序管理”关联小程序。

## 5. 代码示例

### 5.1 发布“扫普通二维码打开小程序”已设置的二维码规则

请求示例

```json
{
  "prefix": "https://weixin.qq.com/qrcodejump"
}
```

返回示例

```json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

### 5.2 发布“扫服务号二维码打开小程序”已设置的二维码规则

请求示例

```json
{
  "prefix": "http://weixin.qq.com/q/02P5KzM_xxxxx"
}
```

返回示例

```json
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
    "错误码": "-1",
    "错误描述": "系统繁忙",
    "解决方案": "系统繁忙"
  },
  {
    "错误码": "0",
    "错误描述": "ok",
    "解决方案": "正常"
  },
  {
    "错误码": "40001",
    "错误描述": "invalid credential  access_token isinvalid or not latest",
    "解决方案": "获取 access_token 时 AppSecret 错误，或者 access_token 无效。请开发者认真比对 AppSecret 的正确性，或查看是否正在为恰当的公众号调用接口"
  },
  {
    "错误码": "44990",
    "错误描述": "接口请求太快",
    "解决方案": "接口请求太快（超过5次/秒）"
  },
  {
    "错误码": "45112",
    "错误描述": "系统繁忙，请稍后重试",
    "解决方案": "请稍后重试"
  },
  {
    "错误码": "85074",
    "错误描述": "小程序未发布",
    "解决方案": "小程序必须先发布代码才可以发布二维码跳转规则"
  },
  {
    "错误码": "85075",
    "错误描述": "个人类型小程序无法设置",
    "解决方案": "个人类型小程序无法设置二维码规则"
  },
  {
    "错误码": "85095",
    "错误描述": "数据异常",
    "解决方案": "数据异常，请删除后重新添加"
  },
  {
    "错误码": "886000",
    "错误描述": "beyond publish count this month",
    "解决方案": "本月发布次数达到上线（100次）"
  },
  {
    "错误码": "886001",
    "错误描述": "系统繁忙，请重试",
    "解决方案": "系统繁忙，请重试"
  }
]
```

## 7. 适用范围

本接口支持「服务号（仅认证）」账号类型调用。其他账号类型如无特殊说明，均不可调用。
