# Intelligent Image Cropping

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: imgAiCrop

This API is used to intelligently detect and crop the subject area of an image.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cv/img/aicrop?access_token=ACCESS_TOCKEN&img_url=ENCODE_URL
```

### Cloud Call

- Call Method: img.aiCrop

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
    "Description": "The URL of the image to detect. If this is provided, the \u0000INLINECODE_1\u0000 parameter is not required."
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
    "Description": "Image file, smaller than 2 MB."
  },
  {
    "Parameter": "ratios",
    "Type": "string",
    "Required": "No",
    "Description": "Aspect ratio. If multiple aspect ratios are provided, separate them with commas (\u0000INLINECODE_3\u0000). Up to 5 aspect ratios are supported."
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
    "Description": "Error Message"
  },
  {
    "Parameter": "results",
    "Type": "objarray",
    "Description": "Intelligent Cropping Results"
  },
  {
    "Parameter": "img_size",
    "Type": "object",
    "Description": "Image Size"
  }
]
```

">

### Res.results(Array) `Object Payload`

Intelligent Cropping Results

```json
[
  {
    "Parameter": "crop_left",
    "Type": "number",
    "Description": "Top-Left X"
  },
  {
    "Parameter": "crop_top",
    "Type": "number",
    "Description": "Top-Left Y"
  },
  {
    "Parameter": "crop_right",
    "Type": "number",
    "Description": "Bottom-Right X"
  },
  {
    "Parameter": "crop_bottom",
    "Type": "number",
    "Description": "Bottom-Right Y"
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

## 4. Notes

1. It supports real-time upload using the `img` parameter, as well as passing an image URL via the `img_url` parameter, allowing the WeChat backend to download the image for recognition.
2. The `ratios` parameter is optional. If left empty, the algorithm will automatically crop to the optimal aspect ratio. If multiple aspect ratios are provided, separate them with commas (`,`). Up to 5 aspect ratios are supported.
3. File size limit: Images must be smaller than 2 MB.

## 5. Code Example

### 5.1 File Upload Request

Request Example

``` bash
curl -F 'img=@test.jpg' -F 'ratios=1,2.35' 'http://api.weixin.qq.com/cv/img/aicrop?access_token=ACCESS_TOCKEN'
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "results": [
    {
      "crop_left": 112,
      "crop_top": 0,
      "crop_right": 839,
      "crop_bottom": 727
    },
    {
       "crop_left": 0,
       "crop_top": 205,
       "crop_right": 965,
       "crop_bottom": 615
   }
  ],
  "img_size": {
    "w": 966,
    "h": 728
  }
}
```

### 5.2 URL Upload Request

Request Example

``` bash
curl -F 'ratios=1,2.35' "http://api.weixin.qq.com/cv/img/aicrop?img_url=ENCODE_URL&access_token=ACCESS_TOCKEN"
```

Response Example

``` json
{
    "errcode": 0, 
    "errmsg": "ok", 
    "results": [ //Intelligent cropping results
        {
            "crop_left": 112, 
            "crop_top": 0, 
            "crop_right": 839, 
            "crop_bottom": 727
        }, 
        {
            "crop_left": 0, 
            "crop_top": 205, 
            "crop_right": 965, 
            "crop_bottom": 615
        }
    ], 
    "img_size": { //Image size
        "w": 966, 
        "h": 728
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
    "Solution": "Incorrect AppSecret when obtaining access_token, or the access_token is invalid. Developers should carefully verify the correctness of the AppSecret or check if the API is being called for the appropriate Official Account."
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
