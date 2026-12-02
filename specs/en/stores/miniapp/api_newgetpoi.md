# Get Store Details

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: newgetpoi

This API is used to retrieve store details.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/wxa/get_store_info?access_token=ACCESS_TOKEN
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
    "Parameter": "poi_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "The store ID returned after successfully adding a store to Mini Program."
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
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "poi_id":"472671857"
}
```

Response Example

``` json
{
    "errcode": 0,
    "errmsg": "ok",
    "business": {
        "base_info": {
            "business_name": "Longdi Community Delicatessen",
            "address": "Beside Asheng Computer, Longdi Community, Zhongdu Avenue, Sheli Street",
            "telephone": "12345678",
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
            "status": 2,
            "district": "value",
            "qualification_num": "91750100ME2XCR6A70",
            "qualification_name": "Longdi Community Delicatessen"
        }
    }
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect when obtaining the access_token, or the access_token is invalid. Please verify the correctness of the AppSecret or ensure that the API is called for the correct Official Account."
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
