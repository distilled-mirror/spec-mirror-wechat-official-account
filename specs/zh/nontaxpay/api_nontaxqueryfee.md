# 查询应收信息

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：nontaxqueryfee

本接口提供给委办局用于查询应收信息

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/nontax/queryfee?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口不支持第三方平台调用。

## 2. 请求参数

### 查询参数 `Query String Parameters`

```json
[
  {
    "参数名": "access_token",
    "类型": "string",
    "必填": "是",
    "说明": "接口调用凭证，可使用 [access_token](/doc/service/api/base/api_getaccesstoken)"
  }
]
```

### 请求体 `Request Payload`

```json
[
  {
    "参数名": "appid",
    "类型": "string",
    "必填": "是",
    "说明": "appid"
  },
  {
    "参数名": "service_id",
    "类型": "number",
    "必填": "是",
    "说明": "服务id"
  },
  {
    "参数名": "bank_id",
    "类型": "string",
    "必填": "否",
    "说明": "银行id（由微信非税平台分配的全局唯一id），不指定时在已配置的银行列表中随机选择"
  },
  {
    "参数名": "payment_notice_no",
    "类型": "string",
    "必填": "是",
    "说明": "缴费通知书编号"
  },
  {
    "参数名": "department_code",
    "类型": "string",
    "必填": "是",
    "说明": "执收单位编码"
  },
  {
    "参数名": "payment_notice_type",
    "类型": "number",
    "必填": "否",
    "说明": "通知书类型，1：普通通知书类型；2：处罚通知书类型"
  },
  {
    "参数名": "region_code",
    "类型": "string",
    "必填": "是",
    "说明": "行政区划代码"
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
    "说明": "返回码"
  },
  {
    "参数名": "errmsg",
    "类型": "string",
    "说明": "返回码描述"
  },
  {
    "参数名": "user_name",
    "类型": "string",
    "说明": "用户姓名"
  },
  {
    "参数名": "fee",
    "类型": "number",
    "说明": "总金额（单位是分）"
  },
  {
    "参数名": "items",
    "类型": "object",
    "说明": "缴费子项目详情"
  },
  {
    "参数名": "payment_notice_no",
    "类型": "string",
    "说明": "缴费通知书编号"
  },
  {
    "参数名": "department_code",
    "类型": "string",
    "说明": "执收单位编码"
  },
  {
    "参数名": "department_name",
    "类型": "string",
    "说明": "执收单位名称"
  },
  {
    "参数名": "payment_notice_type",
    "类型": "number",
    "说明": "通知书类型"
  },
  {
    "参数名": "region_code",
    "类型": "string",
    "说明": "行政区划代码"
  },
  {
    "参数名": "payment_notice_create_time",
    "类型": "number",
    "说明": "缴费通知书创建时间（时间戳，单位是秒"
  },
  {
    "参数名": "payment_expire_date",
    "类型": "string",
    "说明": "限缴日期，格式YYYYMMDD"
  }
]
```

### Res.items `Object Payload`

缴费子项目详情

```json
[
  {
    "参数名": "no",
    "类型": "number",
    "说明": "项目号，如1，2，3"
  },
  {
    "参数名": "item_id",
    "类型": "string",
    "说明": "项目编码"
  },
  {
    "参数名": "item_name",
    "类型": "string",
    "说明": "项目名称"
  },
  {
    "参数名": "overdue",
    "类型": "number",
    "说明": "滞纳金（单位是分）"
  },
  {
    "参数名": "penalty",
    "类型": "number",
    "说明": "加罚金额（单位是分）"
  },
  {
    "参数名": "fee",
    "类型": "number",
    "说明": "金额（包含滞纳金和加罚金额，单位是分）"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
  "appid":"wx5f6e43071809a9dd",
  "service_id": 123,
  "bank_id":"470690268",
  "payment_notice_no":"440204190185356",
  "department_code":"143605002004",
  "payment_notice_type":1,
  "region_code":"440000"
}
```

返回示例

``` json
{
  "department_code":"143605002004",
  "department_name":"韶关市公安局交警支队市区一大队",
  "errcode":0,
  "errmsg":"通知书未缴款",
  "fee":20000,
  "items":[
    {
      "fee":20000,
      "item_id":"103050101200",
      "item_name":"交通违法罚款",
      "no":1,
      "overdue":0
    }
  ],
  "payment_notice_create_time":1508806661,
  "payment_notice_no":"440204190185356",
  "payment_notice_type":1,
  "region_code":"440000",
  "user_name":"叶*梅"
}
```

## 6. 错误码

以下是本接口的错误码列表，其他错误码可参考 [通用错误码](/doc/oplatform/developers/errCode/README.md)；调用接口遇到报错，可使用官方提供的 [API 诊断工具](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) 辅助定位和分析问题。

```json
[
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
    "小程序": "仅认证",
    "公众号": "仅认证",
    "服务号": "仅认证"
  }
]
```

- 仅认证：表示仅允许企业主体已认证账号调用，未认证或不支持认证的账号无法调用。
- 其他未明确声明的账号类型，如无特殊说明，均不可调用此接口。
