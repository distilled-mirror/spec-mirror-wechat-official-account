# 批量更新报销发票状态

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：invoicereimburseupdatestatusbatch

发票平台可以通过该接口对某一张发票进行锁定、解锁和报销操作，注意，报销状态为不可逆状态，请开发者慎重调用。

注意：

1 报销方须保证在报销、锁定、解锁后及时将状态同步至微信侧，保证用户发票可以正常使用

2 批量更新发票状态接口为事务性操作，如果其中一张发票更新失败，列表中的其它发票状态更新也会无法执行，恢复到接口调用前的状态

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/card/invoice/reimburse/updatestatusbatch?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：26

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
    "参数名": "openid",
    "类型": "string",
    "必填": "是",
    "说明": "用户openid"
  },
  {
    "参数名": "reimburse_status",
    "类型": "string",
    "必填": "是",
    "说明": "发票报销状态"
  },
  {
    "参数名": "invoice_list",
    "类型": "objarray",
    "必填": "是",
    "说明": "发票列表"
  }
]
```

">

### Body.invoice_list(Array) `Object Payload`

发票列表

```json
[
  {
    "参数名": "card_id",
    "类型": "string",
    "必填": "是",
    "说明": "发票卡券的card_id"
  },
  {
    "参数名": "encrypt_code",
    "类型": "string",
    "必填": "是",
    "说明": "发票卡券的加密code，和card_id共同构成一张发票卡券的唯一标识"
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

发票状态码及状态含义如下：
|状态	|含义|
|---|---|
|INVOICE_REIMBURSE_INIT| 发票初始状态，未锁定，可提交报销|
|INVOICE_REIMBURSE_LOCK|	发票已锁定，无法重复提交报销|
|INVOICE_REIMBURSE_CLOSURE|	发票已核销，从用户卡包中移除|

## 5. 代码示例

请求示例

``` json
{
    "openid": "{openid}",
    "reimburse_status": "{reimburse_status}",
    "invoice_list":
    [
        {"card_id":"cardid_1","encrypt_code":"encrypt_code_1"},
        {"card_id":"cardid_2","encrypt_code":"encrypt_code_2"}
    ]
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
    "错误码": "40001",
    "错误描述": "invalid credential  access_token isinvalid or not latest",
    "解决方案": "access_token 无效或不为最新获取的 access_token，请开发者确认access_token的有效性"
  }
]
```

## 7. 适用范围

本接口在不同账号类型下的可调用情况：

```json
[
  {
    "小程序": "仅认证",
    "公众号": "✔",
    "服务号": "✔",
    "移动应用": "✔"
  }
]
```

- 仅认证：表示仅允许企业主体已认证账号调用，未认证或不支持认证的账号无法调用。
- ✔：该账号可调用此接口。
- 其他未明确声明的账号类型，如无特殊说明，均不可调用此接口。
