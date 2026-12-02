# Get Store List

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: newgetpoilist

This API is used to retrieve the list of stores

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/wxa/get_store_list?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 8-10, 13

- After the service provider obtains one of the permission set authorizations, it can use [authorizer_access_token](/doc/oplatform/developers/dev/AuthorizerAccessToken.en.md) to call on behalf of Merchant, for details please refer to [Third-party Call](/doc/oplatform/Third-party_Platforms/2.0/Before_Develop/call_interface.en.md) documentation.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "offset",
    "Type": "number",
    "Required": "Yes",
    "Description": "The initial offset position for retrieving the store list, starting from 0"
  },
  {
    "Parameter": "limit",
    "Type": "number",
    "Required": "Yes",
    "Description": "Number of stores to retrieve"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "errcode",
    "Type": "number",
    "Description": "Error code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error description"
  },
  {
    "Parameter": "business_list",
    "Type": "objarray",
    "Description": "Store list"
  },
  {
    "Parameter": "total_count",
    "Type": "number",
    "Description": "Total number of stores"
  }
]
```

">

### Res.business_list(Array) `Object Payload`

Store list

```json
[
  {
    "Parameter": "poi_id",
    "Type": "string",
    "Description": "Store ID"
  },
  {
    "Parameter": "business_name",
    "Type": "string",
    "Description": "Store name"
  },
  {
    "Parameter": "longitude",
    "Type": "string",
    "Description": "Longitude"
  },
  {
    "Parameter": "latitude",
    "Type": "string",
    "Description": "Latitude"
  },
  {
    "Parameter": "province",
    "Type": "string",
    "Description": "Province"
  },
  {
    "Parameter": "city",
    "Type": "string",
    "Description": "City"
  },
  {
    "Parameter": "district",
    "Type": "string",
    "Description": "District"
  },
  {
    "Parameter": "address",
    "Type": "string",
    "Description": "Detailed address"
  },
  {
    "Parameter": "telephone",
    "Type": "string",
    "Description": "Phone numbers. Multiple numbers are supported, separated by semicolons. Example: 010-6666666-111; 010-6666666; 010-6666666-222"
  },
  {
    "Parameter": "photo_list",
    "Type": "objarray",
    "Description": "Store image list"
  },
  {
    "Parameter": "qualification_name",
    "Type": "string",
    "Description": "Name on the business license"
  },
  {
    "Parameter": "qualification_num",
    "Type": "string",
    "Description": "Business license number"
  },
  {
    "Parameter": "open_time",
    "Type": "string",
    "Description": "Store opening hours"
  },
  {
    "Parameter": "status",
    "Type": "number",
    "Description": "Review status. 1 - Approved, 2 - Under Review, 3 - Rejected"
  }
]
```

__photo_list">

### Res.business_list(Array).photo_list `Object Payload`

Store image list

```json
[
  {
    "Parameter": "photo_url",
    "Type": "string",
    "Description": "Image URL"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "offset": 0,
  "limit": 10
}
```

Response Example

``` json
{
    "errcode": 0,
    "errmsg": "ok",
    "business_list": [
        {
            "base_info": {
                "business_name": "Overspeed Angel Club",
                "address": "19 Xinhua Road",
                "telephone": "12345678",
                "categories": [],
                "city": "Handan City",
                "province": "Hebei Province",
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
                "district": "Quzhou County",
                "qualification_list": [],
                "qualification_num": "01650100NE2XCT6Z70",
                "qualification_name": "Overspeed Angel Club"
            }
        },
        {
            "base_info": {
                "business_name": "Longdi Community Delicatessen Shop",
                "address": "Next to Asheng Computer, Longdi Community, Zhongdu Avenue, Sheli Street",
                "telephone": "12345678",
                "categories": [],
                "city": "Harbin City",
                "province": "Heilongjiang Province",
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
                "district": "Acheng District",
                "qualification_list": [],
                "qualification_num": "91750100ME2XCR6A70",
                "qualification_name": "Longdi Community Delicatessen Shop"
            }
        }
    ],
    "total_count": 2
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect when fetching the access_token, or the access_token is invalid. Please verify the correctness of the AppSecret or ensure that the API call is intended for the correct official account."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "✔",
    "Service Account": "✔"
  }
]
```

- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
