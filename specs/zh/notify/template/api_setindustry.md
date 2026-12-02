# 设置所属行业

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：setIndustry

本接口用于修改账号所属行业，修改行业后，你在原有行业中的模板将会被删除。

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/cgi-bin/template/api_set_industry?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：7、100-101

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
    "参数名": "industry_id1",
    "类型": "string",
    "必填": "是",
    "示例": "1",
    "说明": "公众号模板消息所属行业编号"
  },
  {
    "参数名": "industry_id2",
    "类型": "string",
    "必填": "是",
    "示例": "4",
    "说明": "公众号模板消息所属行业编号"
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

每月可修改行业1次，账号仅可使用所属行业中相关的模板

**行业代码查询**

| 主行业 | 副行业 | 代码 |
| --- | --- | --- |
| IT科技 | 互联网/电子商务 | 1 |
| IT科技 | IT软件与服务 | 2 |
| IT科技 | IT硬件与设备 | 3 |
| IT科技 | 电子技术 | 4 |
| IT科技 | 通信与运营商 | 5 |
| IT科技 | 网络游戏 | 6 |
| 金融业 | 银行 | 7 |
| 金融业 | 基金理财信托 | 8 |
| 金融业 | 保险 | 9 |
| 餐饮 | 餐饮 | 10 |
| 酒店旅游 | 酒店 | 11 |
| 酒店旅游 | 旅游 | 12 |
| 运输与仓储 | 快递 | 13 |
| 运输与仓储 | 物流 | 14 |
| 运输与仓储 | 仓储 | 15 |
| 教育 | 培训 | 16 |
| 教育 | 院校 | 17 |
| 政府与公共事业 | 学术科研 | 18 |
| 政府与公共事业 | 交警 | 19 |
| 政府与公共事业 | 博物馆 | 20 |
| 政府与公共事业 | 公共事业非盈利机构 | 21 |
| 医药护理 | 医药医疗 | 22 |
| 医药护理 | 护理美容 | 23 |
| 医药护理 | 保健与卫生 | 24 |
| 交通工具 | 汽车相关 | 25 |
| 交通工具 | 摩托车相关 | 26 |
| 交通工具 | 火车相关 | 27 |
| 交通工具 | 飞机相关 | 28 |
| 房地产 | 建筑 | 29 |
| 房地产 | 物业 | 30 |
| 消费品 | 消费品 | 31 |
| 商业服务 | 法律 | 32 |
| 商业服务 | 会展 | 33 |
| 商业服务 | 中介服务 | 34 |
| 商业服务 | 认证 | 35 |
| 商业服务 | 审计 | 36 |
| 文体娱乐 | 传媒 | 37 |
| 文体娱乐 | 体育 | 38 |
| 文体娱乐 | 娱乐休闲 | 39 |
| 印刷 | 印刷 | 40 |
| 其它 | 其它 | 41 |

## 5. 代码示例

请求示例

``` json
{
  "industry_id1": "1",
  "industry_id2": "4"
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
    "错误描述": "ok",
    "解决方案": "成功"
  }
]
```

## 7. 适用范围

本接口支持「服务号（仅认证）」账号类型调用。其他账号类型如无特殊说明，均不可调用。
