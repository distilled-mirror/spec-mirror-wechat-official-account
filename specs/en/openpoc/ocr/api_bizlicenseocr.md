# Business License Recognition

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: bizlicenseOcr

This API provides OCR recognition capabilities for business licenses.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cv/ocr/bizlicense?access_token=ACCESS_TOCKEN&img_url=ENCODE_URL
```

### Cloud Call

- Call Method: ocr.businessLicense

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
    "Required": "Yes",
    "Description": "The media file identifier in the \u0000INLINECODE_3\u0000, including information such as \u0000INLINECODE_4\u0000, \u0000INLINECODE_5\u0000, and \u0000INLINECODE_6\u0000. If this parameter is provided, the \u0000INLINECODE_7\u0000 parameter is not required."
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
    "Parameter": "reg_num",
    "Type": "string",
    "Description": "Registration Number"
  },
  {
    "Parameter": "serial",
    "Type": "string",
    "Description": "Serial Number"
  },
  {
    "Parameter": "legal_representative",
    "Type": "string",
    "Description": "Legal Representative Name"
  },
  {
    "Parameter": "enterprise_name",
    "Type": "string",
    "Description": "Enterprise Name"
  },
  {
    "Parameter": "type_of_organization",
    "Type": "string",
    "Description": "Organizational Form"
  },
  {
    "Parameter": "address",
    "Type": "string",
    "Description": "Business Premises / Enterprise Address"
  },
  {
    "Parameter": "type_of_enterprise",
    "Type": "string",
    "Description": "Company Type"
  },
  {
    "Parameter": "business_scope",
    "Type": "string",
    "Description": "Business Scope"
  },
  {
    "Parameter": "registered_capital",
    "Type": "string",
    "Description": "Registered Capital"
  },
  {
    "Parameter": "paid_in_capital",
    "Type": "string",
    "Description": "Paid-in Capital"
  },
  {
    "Parameter": "valid_period",
    "Type": "string",
    "Description": "Business Term"
  },
  {
    "Parameter": "registered_date",
    "Type": "string",
    "Description": "Registration Date / Establishment Date"
  },
  {
    "Parameter": "cert_position",
    "Type": "object",
    "Description": "Business License Position"
  },
  {
    "Parameter": "img_size",
    "Type": "object",
    "Description": "Image Size"
  }
]
```

### Res.cert_position `Object Payload`

Business License Position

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

### Res.cert_position.pos `Object Payload`

Position Information

```json
[
  {
    "Parameter": "left_top",
    "Type": "object",
    "Description": "Top-Left Corner Position"
  },
  {
    "Parameter": "right_top",
    "Type": "object",
    "Description": "Top-Right Corner Position"
  },
  {
    "Parameter": "right_bottom",
    "Type": "object",
    "Description": "Bottom-Right Corner Position"
  },
  {
    "Parameter": "left_bottom",
    "Type": "object",
    "Description": "Bottom-Left Corner Position"
  }
]
```

### Res.cert_position.pos.left_top `Object Payload`

Top-Left Corner Position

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

### Res.cert_position.pos.right_top `Object Payload`

Top-Right Corner Position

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

### Res.cert_position.pos.right_bottom `Object Payload`

Bottom-Right Corner Position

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

### Res.cert_position.pos.left_bottom `Object Payload`

Bottom-Left Corner Position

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

- Verified Subscription Accounts, Service Accounts, Enterprise Accounts, and Mini Program can invoke this API directly, with a limit of 100 calls per day. If you require a higher quota, you can purchase additional credits via the [WeChat Service Platform](https://fuwu.weixin.qq.com/service/detail/000ce4cec24ca026d37900ed551415).
- Usage Tips: This is a backend API. You can combine it with Mini Program features such as taking photos and selecting from the album to complete the process of capturing, uploading, recognizing, and returning information from ID card photos. It is suitable for business scenarios that require capturing photos or text information from physical cards or certificates, such as ID cards and bank cards.
- Image specifications: File size must be less than 2 MB.
- The returned fields only include information present in the business license image. If a field is not detected, it will not be returned.

## 5. Code Example

### 5.1 File Upload Request

Request Example

``` bash
curl -F 'img=@test.jpg' "https://api.weixin.qq.com/cv/ocr/bizlicense?access_token=ACCESS_TOCKEN" 
```

Response Example

``` json
{
    "errcode": 0, 
    "errmsg": "ok", 
    "reg_num": "123123",//Registration Number
    "serial": "123123",//Serial Number
    "legal_representative": "Zhang San", //Legal Representative Name
    "enterprise_name": "XX Eating House", //Enterprise Name
    "type_of_organization": "Individual Operation", //Organizational Form
    "address": "No. XX, XX Road, XX District, XX City", //Business Premises / Enterprise Address
    "type_of_enterprise": "xxx", //Company Type
    "business_scope": "Medium-sized restaurant (excluding cold dishes, decorated cakes, and raw seafood).", //Business Scope
    "registered_capital": "2 million", //Registered Capital
    "paid_in_capital": "2 million", //Paid-in Capital
    "valid_period": "January 1, 2019", //Business Term
    "registered_date": "January 1, 2018", //Registration Date / Establishment Date
    "cert_position": { //Business License Position
        "pos": {
            "left_top": {
                "x": 155, 
                "y": 191
            }, 
            "right_top": {
                "x": 725, 
                "y": 157
            }, 
            "right_bottom": {
                "x": 743, 
                "y": 512
            }, 
            "left_bottom": {
                "x": 164, 
                "y": 525
            }
        }
    }, 
    "img_size": { //Image Size
        "w": 966, 
        "h": 728
    }
}
```

### 5.2 URL Upload Request

Request Example

``` bash
curl "https://api.weixin.qq.com/cv/ocr/bizlicense?img_url=ENCODE_URL&access_token=ACCESS_TOCKEN"
```

Response Example

``` json
{
    "errcode": 0, 
    "errmsg": "ok", 
    "reg_num": "123123",//Registration Number
    "serial": "123123",//Serial Number
    "legal_representative": "Zhang San", //Legal Representative Name
    "enterprise_name": "XX Eating House", //Enterprise Name
    "type_of_organization": "Individual Operation", //Organizational Form
    "address": "No. XX, XX Road, XX District, XX City", //Business Premises / Enterprise Address
    "type_of_enterprise": "xxx", //Company Type
    "business_scope": "Medium-sized restaurant (excluding cold dishes, decorated cakes, and raw seafood).", //Business Scope
    "registered_capital": "2 million", //Registered Capital
    "paid_in_capital": "2 million", //Paid-in Capital
    "valid_period": "January 1, 2019", //Business Term
    "registered_date": "January 1, 2018", //Registration Date / Establishment Date
    "cert_position": { //Business License Position
        "pos": {
            "left_top": {
                "x": 155, 
                "y": 191
            }, 
            "right_top": {
                "x": 725, 
                "y": 157
            }, 
            "right_bottom": {
                "x": 743, 
                "y": 512
            }, 
            "left_bottom": {
                "x": 164, 
                "y": 525
            }
        }
    }, 
    "img_size": { //Image Size
        "w": 966, 
        "h": 728
    }
}
```

### 5.3 Cloud Function Invocation Example

Request Example

``` js
cloud.openapi.ocr.businessLicense({
  img: {
    contentType: 'image/png',
    value: Buffer
  }
})
```

Response Example

``` json
{
    "errcode": 0,
    "errmsg": "ok",
    "reg_num": "123123",                                                     //Registration Number
    "serial": "123123",                                                      //Serial Number
    "legalRepresentative": "Zhang San",                                          //Legal Representative Name
    "enterprise_name": "XX Eating House",                                           //Enterprise Name
    "typeOfOrganization": "Individual Operation",                                      //Organizational Form
    "address": "No. XX, XX Road, XX District, XX City",                                           //Business Premises / Enterprise Address
    "typeOfEnterprise": "xxx",                                             //Company Type
    "businessScope": "Medium-sized restaurant (excluding cold dishes, decorated cakes, and raw seafood).",  //Business Scope
    "registeredCapital": "2 million",                                           //Registered Capital
    "paidInCapital": "2 million",                                              //Paid-in Capital
    "validPeriod": "January 1, 2019",                                          //Business Term
    "registeredDate": "January 1, 2018",                                       //Registration Date / Establishment Date
    "certPosition": {                                                       //Business License Position
        "pos": {
            "left_top": {
                "x": 155,
                "y": 191
            },
            "right_top": {
                "x": 725,
                "y": 157
            },
            "right_bottom": {
                "x": 743,
                "y": 512
            },
            "left_bottom": {
                "x": 164,
                "y": 525
            }
        }
    },
    "imgSize": { //Image Size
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
    "Solution": "The system is busy. Please wait a moment and try again."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect when obtaining the access_token, or the access_token is invalid. Please verify the correctness of the AppSecret or ensure you are calling the API for the correct Official Account."
  },
  {
    "Error Code": "101000",
    "Error Description": "invalid image url",
    "Solution": ""
  },
  {
    "Error Code": "101001",
    "Error Description": "certificate not found",
    "Solution": ""
  },
  {
    "Error Code": "101002",
    "Error Description": "decode image failed",
    "Solution": "The image size exceeds the limit: 2 MB for resp_type = 0, and 10 MB for resp_type = 1."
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
