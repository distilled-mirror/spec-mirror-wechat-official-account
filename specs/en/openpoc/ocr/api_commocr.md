# General Print Recognition

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: commocr

This API is used to recognize general printed text.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cv/ocr/comm?access_token=ACCESS_TOCKEN&img_url=ENCODE_URL
```

### Cloud Call

- Call Method: ocr.printedText

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 117

- After the service provider obtains one of the permission set authorizations, it can use [authorizer_access_token](/doc/oplatform/developers/dev/AuthorizerAccessToken.en.md) to call on behalf of Merchant, for details please refer to [Third-party Call](/doc/oplatform/Third-party_Platforms/2.0/Before_Develop/call_interface.en.md) documentation.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Example": "ACCESS_TOCKEN",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  },
  {
    "Parameter": "img_url",
    "Type": "string",
    "Required": "No",
    "Example": "ENCODE_URL",
    "Description": "The URL of the image to be detected. If this parameter is provided, the \u0000INLINECODE_1\u0000 parameter is not required."
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "img",
    "Type": "formdata",
    "Required": "No",
    "Description": "The media file identifier in form-data, containing information such as filename, filelength, and content-type. If this parameter is provided, the \u0000INLINECODE_3\u0000 parameter is not required."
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
    "Description": "Error Code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error Description"
  },
  {
    "Parameter": "items",
    "Type": "objarray",
    "Description": "Recognition Results"
  },
  {
    "Parameter": "img_size",
    "Type": "object",
    "Description": "Image Size"
  }
]
```

">

### Res.items(Array) `Object Payload`

Recognition Results

```json
[
  {
    "Parameter": "pos",
    "Type": "object",
    "Description": "Position Information"
  }
]
```

### Res.img_size `Object Payload`

Image Size

```json
[
  {
    "Parameter": "w",
    "Type": "number",
    "Description": "Width"
  },
  {
    "Parameter": "h",
    "Type": "number",
    "Description": "Height"
  }
]
```

__pos">

### Res.items(Array).pos `Object Payload`

Position Information

```json
[
  {
    "Parameter": "left_top",
    "Type": "object",
    "Description": "Top-left Corner Position"
  },
  {
    "Parameter": "right_top",
    "Type": "object",
    "Description": "Top-right Corner Position"
  },
  {
    "Parameter": "right_bottom",
    "Type": "object",
    "Description": "Bottom-right Corner Position"
  },
  {
    "Parameter": "left_bottom",
    "Type": "object",
    "Description": "Bottom-left Corner Position"
  }
]
```

__pos__left_top">

### Res.items(Array).pos.left_top `Object Payload`

Top-left Corner Position

```json
[
  {
    "Parameter": "x",
    "Type": "number",
    "Description": "x-coordinate"
  },
  {
    "Parameter": "y",
    "Type": "number",
    "Description": "y-coordinate"
  }
]
```

__pos__right_top">

### Res.items(Array).pos.right_top `Object Payload`

Top-right Corner Position

```json
[
  {
    "Parameter": "x",
    "Type": "number",
    "Description": "x-coordinate"
  },
  {
    "Parameter": "y",
    "Type": "number",
    "Description": "y-coordinate"
  }
]
```

__pos__right_bottom">

### Res.items(Array).pos.right_bottom `Object Payload`

Bottom-right Corner Position

```json
[
  {
    "Parameter": "x",
    "Type": "number",
    "Description": "x-coordinate"
  },
  {
    "Parameter": "y",
    "Type": "number",
    "Description": "y-coordinate"
  }
]
```

__pos__left_bottom">

### Res.items(Array).pos.left_bottom `Object Payload`

Bottom-left Corner Position

```json
[
  {
    "Parameter": "x",
    "Type": "number",
    "Description": "x-coordinate"
  },
  {
    "Parameter": "y",
    "Type": "number",
    "Description": "y-coordinate"
  }
]
```

## 4. Notes

- Supports direct invocation by verified Official Accounts (Subscription Accounts, Service Accounts, Enterprise Accounts) and Mini Program. The call frequency is limited to 100 times/day. For higher usage limits, please purchase additional quota via the [WeChat Service Marketplace](https://fuwu.weixin.qq.com/service/detail/000ce4cec24ca026d37900ed551415).
- Usage Tips: This is a backend API. It can be integrated with Mini Program features such as camera capture and album selection, based on your business workload. This allows you to complete the workflow of capturing, uploading, recognizing, and retrieving information from ID card photos, applicable to business scenarios requiring photo or text extraction from physical cards or documents like ID cards and bank cards.
- Image Specifications: File size must be less than 2MB.
- Images can be uploaded in real-time using the `img` parameter, or an image URL can be provided using the `img_url` parameter, which the WeChat backend will download for recognition. The `type` field has two options.

## 5. Code Example

### 5.1 File Upload Request

Request Example

``` bash
curl -F 'img=@test.jpg' "https://api.weixin.qq.com/cv/ocr/comm?access_token=ACCESS_TOCKEN" 
```

Response Example

``` json
{
    "errcode": 0, 
    "errmsg": "ok", 
    "items": [ //Recognition results
        {
            "text": "Tencent", 
            "pos": {
                "left_top": {
                    "x": 575, 
                    "y": 519
                }, 
                "right_top": {
                    "x": 744, 
                    "y": 519
                }, 
                "right_bottom": {
                    "x": 744, 
                    "y": 532
                }, 
                "left_bottom": {
                    "x": 573, 
                    "y": 532
                }
            }
        }, 
        {
            "text": "WeChat Team", 
            "pos": {
                "left_top": {
                    "x": 670, 
                    "y": 516
                }, 
                "right_top": {
                    "x": 762, 
                    "y": 517
                }, 
                "right_bottom": {
                    "x": 762, 
                    "y": 532
                }, 
                "left_bottom": {
                    "x": 670, 
                    "y": 531
                }
            }
        }
    ], 
    "img_size": { //Image size
        "w": 1280, 
        "h": 720
    }
}
```

### 5.2 URL Upload Request

Request Example

``` bash
curl "https://api.weixin.qq.com/cv/ocr/comm?img_url=ENCODE_URL&access_token=ACCESS_TOCKEN"
```

Response Example

``` json
{
    "errcode": 0, 
    "errmsg": "ok", 
    "items": [ //Recognition results
        {
            "text": "Tencent", 
            "pos": {
                "left_top": {
                    "x": 575, 
                    "y": 519
                }, 
                "right_top": {
                    "x": 744, 
                    "y": 519
                }, 
                "right_bottom": {
                    "x": 744, 
                    "y": 532
                }, 
                "left_bottom": {
                    "x": 573, 
                    "y": 532
                }
            }
        }, 
        {
            "text": "WeChat Team", 
            "pos": {
                "left_top": {
                    "x": 670, 
                    "y": 516
                }, 
                "right_top": {
                    "x": 762, 
                    "y": 517
                }, 
                "right_bottom": {
                    "x": 762, 
                    "y": 532
                }, 
                "left_bottom": {
                    "x": 670, 
                    "y": 531
                }
            }
        }
    ], 
    "img_size": { //Image size
        "w": 1280, 
        "h": 720
    }
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System is busy. Please try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect when retrieving the access_token, or the access_token is invalid. Please verify the correctness of the AppSecret, or ensure that the API is being called for the correct Official Account."
  },
  {
    "Error Code": "101000",
    "Error Description": "invalid image url",
    "Solution": ""
  },
  {
    "Error Code": "101002",
    "Error Description": "decode image failed",
    "Solution": "Image size exceeds the limit: resp_type = 0: 2MB, resp_type = 1: 10MB"
  },
  {
    "Error Code": "101003",
    "Error Description": "not enough market quota",
    "Solution": ""
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "✔",
    "Official Account": "Certified Only",
    "Service Account": "Certified Only"
  }
]
```

- ✔：This account type can call this API。
- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
