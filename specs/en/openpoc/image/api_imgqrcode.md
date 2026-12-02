# QR Code/Barcode Recognition

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: imgQrcode

Recognize QR codes, barcodes, DataMatrix, and PDF417 in images

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cv/img/qrcode?access_token=ACCESS_TOKEN&img_url=https://example.com/img.jpg
```

### Cloud Call

- Call Method: img.scanQRCode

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
    "Example": "ACCESS_TOKEN",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  },
  {
    "Parameter": "img_url",
    "Type": "string",
    "Required": "No",
    "Example": "https://example.com/img.jpg",
    "Description": "Image URL"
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
    "Description": "Image file, limit 

### Res.code_results(Array) `Object Payload`

Processing Result

```json
[
  {
    "Parameter": "type_name",
    "Type": "string",
    "Description": "Code Type"
  },
  {
    "Parameter": "data",
    "Type": "string",
    "Description": "Code Information"
  },
  {
    "Parameter": "pos",
    "Type": "object",
    "Description": "Code Coordinates"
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

### Res.code_results(Array).pos `Object Payload`

Code Coordinates

```json
[
  {
    "Parameter": "left_top",
    "Type": "object",
    "Description": "Top-left position"
  },
  {
    "Parameter": "right_top",
    "Type": "object",
    "Description": "Top-right position"
  },
  {
    "Parameter": "right_bottom",
    "Type": "object",
    "Description": "Bottom-right position"
  },
  {
    "Parameter": "left_bottom",
    "Type": "object",
    "Description": "Bottom-left position"
  }
]
```

__pos__left_top">

### Res.code_results(Array).pos.left_top `Object Payload`

Top-left position

```json
[
  {
    "Parameter": "x",
    "Type": "number",
    "Description": "X-coordinate"
  },
  {
    "Parameter": "y",
    "Type": "number",
    "Description": "Y-coordinate"
  }
]
```

__pos__right_top">

### Res.code_results(Array).pos.right_top `Object Payload`

Top-right position

```json
[
  {
    "Parameter": "x",
    "Type": "number",
    "Description": "X-coordinate"
  },
  {
    "Parameter": "y",
    "Type": "number",
    "Description": "Y-coordinate"
  }
]
```

__pos__right_bottom">

### Res.code_results(Array).pos.right_bottom `Object Payload`

Bottom-right position

```json
[
  {
    "Parameter": "x",
    "Type": "number",
    "Description": "X-coordinate"
  },
  {
    "Parameter": "y",
    "Type": "number",
    "Description": "Y-coordinate"
  }
]
```

__pos__left_bottom">

### Res.code_results(Array).pos.left_bottom `Object Payload`

Bottom-left position

```json
[
  {
    "Parameter": "x",
    "Type": "number",
    "Description": "X-coordinate"
  },
  {
    "Parameter": "y",
    "Type": "number",
    "Description": "Y-coordinate"
  }
]
```

## 4. Notes

1. Images can be uploaded in real-time using the `img` parameter, or the image URL can be transmitted using the `img_url` parameter for WeChat to download and recognize from the server side.
2. The file size must be less than 2MB.
3. Recognition is supported for barcodes, QR codes, DataMatrix, and PDF417.
4. QR codes and DataMatrix codes return position coordinates; barcodes and PDF417 codes do not currently return position coordinates.

## 5. Code Example

### 5.1 File Link Request

Request Example

``` json
curl 'https://api.weixin.qq.com/cv/img/qrcode?img_url=ENCODE_URL&access_token=ACCESS_TOCKEN'
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "code_results": [
    {
      "type_name": "QR_CODE",
      "data": "https://www.qq.com",
      "pos": {
        "left_top": {
          "x": 585,
          "y": 378
        },
        "right_top": {
          "x": 828,
          "y": 378
        },
        "right_bottom": {
          "x": 828,
          "y": 618
        },
        "left_bottom": {
          "x": 585,
          "y": 618
        }
      }
    }
  ],
  "img_size": {
    "w": 1000,
    "h": 900
  }
}
```

### 5.2 File Upload Request

Request Example

``` bash
curl -F 'img=@test.jpg' 'https://api.weixin.qq.com/cv/img/qrcode?access_token=ACCESS_TOCKEN'
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "code_results": [
    {
      "type_name": "QR_CODE",
      "data": "https://www.qq.com",
      "pos": {
        "left_top": {
          "x": 585,
          "y": 378
        },
        "right_top": {
          "x": 828,
          "y": 378
        },
        "right_bottom": {
          "x": 828,
          "y": 618
        },
        "left_bottom": {
          "x": 585,
          "y": 618
        }
      }
    }
  ],
  "img_size": {
    "w": 1000,
    "h": 900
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
    "Solution": "System Error"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Incorrect AppSecret when obtaining access_token, or invalid access_token. Developers should verify the correctness of the AppSecret or ensure that the API is being called for the correct Official Account."
  },
  {
    "Error Code": "101000",
    "Error Description": "invalid image url",
    "Solution": "Invalid Image URL"
  },
  {
    "Error Code": "101002",
    "Error Description": "invalid image data",
    "Solution": "Invalid Image Data"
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
