# 获取门店列表

[调试诊断](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> 接口应在服务器端调用，不可在前端（小程序、网页、APP等）直接调用，具体可参考[接口调用指南](/doc/oplatform/developers/dev/guide.md)。

接口英文名：newgetpoilist

本接口用于获取门店列表

## 1. 调用方式

### HTTPS 调用

```bash
POST https://api.weixin.qq.com/wxa/get_store_list?access_token=ACCESS_TOKEN
```

### 云调用

- 本接口不支持云调用。

### 第三方调用

- 本接口支持第三方平台代商家调用。

- 该接口所属的权限集 id 为：8-10、13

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
    "参数名": "offset",
    "类型": "number",
    "必填": "是",
    "说明": "获取门店列表的初始偏移位置，从0开始计数"
  },
  {
    "参数名": "limit",
    "类型": "number",
    "必填": "是",
    "说明": "获取门店个数"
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
  },
  {
    "参数名": "business_list",
    "类型": "objarray",
    "说明": "门店列表"
  },
  {
    "参数名": "total_count",
    "类型": "number",
    "说明": "门店总数"
  }
]
```

">

### Res.business_list(Array) `Object Payload`

门店列表

```json
[
  {
    "参数名": "poi_id",
    "类型": "string",
    "说明": "门店id"
  },
  {
    "参数名": "business_name",
    "类型": "string",
    "说明": "门店名称"
  },
  {
    "参数名": "longitude",
    "类型": "string",
    "说明": "经度"
  },
  {
    "参数名": "latitude",
    "类型": "string",
    "说明": "纬度"
  },
  {
    "参数名": "province",
    "类型": "string",
    "说明": "省份"
  },
  {
    "参数名": "city",
    "类型": "string",
    "说明": "城市"
  },
  {
    "参数名": "district",
    "类型": "string",
    "说明": "区"
  },
  {
    "参数名": "address",
    "类型": "string",
    "说明": "详细地址"
  },
  {
    "参数名": "telephone",
    "类型": "string",
    "说明": "电话，可多个，使用英文分号间隔 010-6666666-111;   010-6666666; 010- 6666666-222"
  },
  {
    "参数名": "photo_list",
    "类型": "objarray",
    "说明": "门店图片列表"
  },
  {
    "参数名": "qualification_name",
    "类型": "string",
    "说明": "营业执照的名称"
  },
  {
    "参数名": "qualification_num",
    "类型": "string",
    "说明": "营业执照号"
  },
  {
    "参数名": "open_time",
    "类型": "string",
    "说明": "门店开放时间"
  },
  {
    "参数名": "status",
    "类型": "number",
    "说明": "审核结果，1-审核通过，2-审核中，3-审核失败"
  }
]
```

__photo_list">

### Res.business_list(Array).photo_list `Object Payload`

门店图片列表

```json
[
  {
    "参数名": "photo_url",
    "类型": "string",
    "说明": "图片url"
  }
]
```

## 4. 注意事项

本接口无特殊注意事项

## 5. 代码示例

请求示例

``` json
{
  "offset": 0,
  "limit": 10
}
```

返回示例

``` json
{
    "errcode": 0,
    "errmsg": "ok",
    "business_list": [
        {
            "base_info": {
                "business_name": "超速天使俱乐部",
                "address": "新华路19",
                "telephone": "12345678",
                "categories": [],
                "city": "邯郸市",
                "province": "河北省",
                "longitude": 114.958480835,
                "latitude": 36.7714881897,
                "photo_list": [
                    {
                        "photo_url": "http://mmbiz.qpic.cn/mmbiz_jpg/tW66AWvE2K4e52sLYyA90ZKuicdfhkf5ibQk1icmcRWjrMxmVibo8sVQAllABxG5ic0D5x62gfsPVL4aibxQ2SicfPyjQ/0?wx_fmt=jpeg"
                    }
                ],
                "open_time": "10:00-21:00",
                "poi_id": "472665875",
                "status": 1,
                "district": "曲周县",
                "qualification_list": [],
                "qualification_num": "01650100NE2XCT6Z70",
                "qualification_name": "超速天使俱乐部"
            }
        },
        {
            "base_info": {
                "business_name": "龙涤小区熟食店",
                "address": "舍利街道中都大道龙涤小区阿升电脑旁",
                "telephone": "12345678",
                "categories": [],
                "city": "哈尔滨市",
                "province": "黑龙江省",
                "longitude": 126.94355011,
                "latitude": 45.556098938,
                "photo_list": [
                    {
                        "photo_url": "http://mmbiz.qpic.cn/mmbiz_png/tW66AWvE2K6icjle1q6nbfKr0HMibzxKqOUfG1hARktHV84ZZojt9cXZ0UicDevZQUicckPw68lfo2Le3RjpEo6oLg/0?wx_fmt=png"
                    }
                ],
                "open_time": "11:00-12:00",
                "poi_id": "472671857",
                "status": 3,
                "district": "阿城区",
                "qualification_list": [],
                "qualification_num": "91750100ME2XCR6A70",
                "qualification_name": "龙涤小区熟食店"
            }
        }
    ],
    "total_count": 2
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
    "公众号": "✔",
    "服务号": "✔"
  }
]
```

- ✔：该账号可调用此接口。
- 其他未明确声明的账号类型，如无特殊说明，均不可调用此接口。
