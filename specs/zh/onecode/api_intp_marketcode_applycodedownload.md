# 下载二维码包接口

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：intp_marketcode_applycodedownload

下载生成的二维码数据包

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/intp/marketcode/applycodedownload?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：46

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
    "参数名": "application_id",
    "类型": "number",
    "必填": "是",
    "说明": "申请单号"
  },
  {
    "参数名": "code_start",
    "类型": "number",
    "必填": "是",
    "说明": "开始位置，来自查询二维码申请接口"
  },
  {
    "参数名": "code_end",
    "类型": "number",
    "必填": "是",
    "说明": "结束位置，来自查询二维码申请接口"
  }
]
```

## 3. 返回参数

### 返回体 `Response Payload`

```json
[
  {
    "参数名": "buffer",
    "类型": "formdata",
    "说明": "文件buffer，需要先base64 decode，再做解密操作（解密参见3.1）"
  },
  {
    "参数名": "errcode",
    "类型": "number",
    "说明": "返回状态码"
  },
  {
    "参数名": "errmsg",
    "类型": "string",
    "说明": "错误提示"
  }
]
```

## 4. 注意事项

下载前需确保申请单状态为FINISH

## 5. 代码示例

请求示例

``` json
{
  "application_id":581865877,
  "code_start": 0,
  "code_end": 49999
}
```

返回示例

``` json
{
  "errcode":0,
  "errmsg":"ok",
  "buffer": "ajfiwejfoiawjfijweofi"
}
```

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
  {
    "错误码": "40001",
    "错误描述": "invalid credential  access_token isinvalid or not latest",
    "解决方案": "access_token 无效或不为最新获取的 access_token，请开发者确认access_token的有效性"
  }
]
```

## 7. 适用范围

本接口支持「服务号（需申请）」账号类型调用。其他账号类型如无特殊说明，均不可调用。
