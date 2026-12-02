# Vehicle License Recognition

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: drivingocr

Provides OCR recognition for vehicle license information

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cv/ocr/driving?access_token=ACCESS_TOCKEN&img_url=ENCODE_URL
```

### Cloud Call

- Call Method: ocr.drivingLicense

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
    "Description": "The URL of the image to be detected. If this is provided, the img parameter is not required."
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
    "Description": "The media file identifier in form-data, including filename, filelength, content-type, etc. If this is provided, the img_url parameter is not required."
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
    "Parameter": "plate_num",
    "Type": "string",
    "Description": "License Plate Number"
  },
  {
    "Parameter": "vehicle_type",
    "Type": "string",
    "Description": "Vehicle Type"
  },
  {
    "Parameter": "owner",
    "Type": "string",
    "Description": "Owner"
  },
  {
    "Parameter": "addr",
    "Type": "string",
    "Description": "Address"
  },
  {
    "Parameter": "use_character",
    "Type": "string",
    "Description": "Usage"
  },
  {
    "Parameter": "model",
    "Type": "string",
    "Description": "Brand and Model"
  },
  {
    "Parameter": "vin",
    "Type": "string",
    "Description": "Vehicle Identification Number (VIN)"
  },
  {
    "Parameter": "engine_num",
    "Type": "string",
    "Description": "Engine Number"
  },
  {
    "Parameter": "register_date",
    "Type": "string",
    "Description": "Registration Date"
  },
  {
    "Parameter": "issue_date",
    "Type": "string",
    "Description": "Issue Date"
  },
  {
    "Parameter": "plate_num_b",
    "Type": "string",
    "Description": "License Plate Number"
  },
  {
    "Parameter": "record",
    "Type": "string",
    "Description": "Plate Number"
  },
  {
    "Parameter": "passengers_num",
    "Type": "string",
    "Description": "Approved Passenger Capacity"
  },
  {
    "Parameter": "total_quality",
    "Type": "string",
    "Description": "Gross Vehicle Weight"
  },
  {
    "Parameter": "prepare_quality",
    "Type": "string",
    "Description": "Curb Weight"
  }
]
```

## 4. Notes

- Certified Official Accounts (Subscription, Service, or Enterprise) and Mini Program can call this interface directly, with a limit of 100 calls per day. For higher call quotas, please purchase the service via the [Service Platform](https://fuwu.weixin.qq.com/service/detail/000ce4cec24ca026d37900ed551415).
- Tips: This is a backend interface. It can be used in conjunction with Mini Program 's photo capture and album selection features to complete the workflow of photo collection, upload, recognition, and information return. This is suitable for business scenarios that require collecting photos or text information from physical cards or certificates, such as ID cards and bank cards.
- Image Description: File size limit: less than 2MB
- Images can be uploaded in real-time using the img parameter, or the image URL can be passed using the img_url parameter for WeChat's backend to download and recognize. The type parameter has two options

## 5. Code Example

### 5.1 File Upload Request

Request Example

``` bash
curl -F 'img=@test.jpg' "https://api.weixin.qq.com/cv/ocr/driving?access_token=ACCESS_TOCKEN"
```

Response Example

``` json
{
    "errcode": 0,
    "errmsg": "ok",
    "plate_num": "Yuexxxxx", //License Plate Number
    "vehicle_type": "Small Passenger Car", //Vehicle Type
    "owner": "Dongguan Cityxxxxx Machinery Factory", //Owner
    "addr": "No.xxxxx, Dongguan City, Guangdong Province", //Address
    "use_character": "Non-commercial", //Usage
    "model": "JAC HFCxxxxxxx", //Brand and Model
    "vin": "LJ166xxxxxxxx51", //Vehicle Identification Number (VIN)
    "engine_num": "J3xxxxx3", //Engine Number
    "register_date": "2018-07-06", //Registration Date
    "issue_date": "2018-07-01", //Issue Date
    "plate_num_b": "Yuexxxxx", //License Plate Number
    "record": "441xxxxxx3", //Plate Number
    "passengers_num": "7 persons", //Approved Passenger Capacity
    "total_quality": "2700kg", //Gross Vehicle Weight
    "prepare_quality": "1995kg" //Curb Weight
    "overall_size": "4582x1795x1458mm" //Overall Dimensions
    "card_position_front": {//Front Card Position (returned only if the front of the card is detected)
        "pos": {
            "left_top": {
                "x": 119, 
                "y": 2925
            }, 
            "right_top": {
                "x": 1435, 
                "y": 2887
            }, 
            "right_bottom": {
                "x": 1435, 
                "y": 3793
            }, 
            "left_bottom": {
                "x": 119, 
                "y": 3831
            }
        }
    }, 
    "card_position_back": {//Back Card Position (returned only if the back of the card is detected)
        "pos": {
            "left_top": {
                "x": 1523, 
                "y": 2849
            }, 
            "right_top": {
                "x": 2898, 
                "y": 2887
            }, 
            "right_bottom": {
                "x": 2927, 
                "y": 3831
            }, 
            "left_bottom": {
                "x": 1523, 
                "y": 3831
            }
        }
    }, 
    "img_size": {//Image Size
        "w": 3120, 
        "h": 4208
    }
}
```

### 5.2 Upload URL Request

Request Example

``` bash
curl https://api.weixin.qq.com/cv/ocr/driving?img_url=ENCODE_URL&access_token=ACCESS_TOCKEN
```

Response Example

``` json
{
    "errcode": 0,
    "errmsg": "ok",
    "plate_num": "Yuexxxxx", //License Plate Number
    "vehicle_type": "Small Passenger Car", //Vehicle Type
    "owner": "Dongguan Cityxxxxx Machinery Factory", //Owner
    "addr": "No.xxxxx, Dongguan City, Guangdong Province", //Address
    "use_character": "Non-commercial", //Usage
    "model": "JAC HFCxxxxxxx", //Brand and Model
    "vin": "LJ166xxxxxxxx51", //Vehicle Identification Number (VIN)
    "engine_num": "J3xxxxx3", //Engine Number
    "register_date": "2018-07-06", //Registration Date
    "issue_date": "2018-07-01", //Issue Date
    "plate_num_b": "Yuexxxxx", //License Plate Number
    "record": "441xxxxxx3", //Plate Number
    "passengers_num": "7 persons", //Approved Passenger Capacity
    "total_quality": "2700kg", //Gross Vehicle Weight
    "prepare_quality": "1995kg" //Curb Weight
    "overall_size": "4582x1795x1458mm" //Overall Dimensions
    "card_position_front": {//Front Card Position (returned only if the front of the card is detected)
        "pos": {
            "left_top": {
                "x": 119, 
                "y": 2925
            }, 
            "right_top": {
                "x": 1435, 
                "y": 2887
            }, 
            "right_bottom": {
                "x": 1435, 
                "y": 3793
            }, 
            "left_bottom": {
                "x": 119, 
                "y": 3831
            }
        }
    }, 
    "card_position_back": {//Back Card Position (returned only if the back of the card is detected)
        "pos": {
            "left_top": {
                "x": 1523, 
                "y": 2849
            }, 
            "right_top": {
                "x": 2898, 
                "y": 2887
            }, 
            "right_bottom": {
                "x": 2927, 
                "y": 3831
            }, 
            "left_bottom": {
                "x": 1523, 
                "y": 3831
            }
        }
    }, 
    "img_size": {//Image Size
        "w": 3120, 
        "h": 4208
    }
}
```

### 5.3 Cloud Function Call Example

Request Example

``` js
const cloud = require('wx-server-sdk')
cloud.init({
  env: cloud.DYNAMIC_CURRENT_ENV,
})
exports.main = async (event, context) => {
  try {
    const result = await cloud.openapi.ocr.vehicleLicense({
        "type": 'photo',
        "imgUrl": 'ENCODE_URL'
      })
    return result
  } catch (err) {
    return err
  }
}
```

Response Example

```json
{
  "vehicleType": "Small Passenger Car",
  "owner": "Dongguan Cityxxxxx Machinery Factory",
  "addr": "No.xxxxx, Dongguan City, Guangdong Province",
  "useCharacter": "Non-commercial",
  "model": "JAC HFCxxxxxxx",
  "vin": "LJ166xxxxxxxx51",
  "engineNum": "J3xxxxx3",
  "registerDate": "2018-07-06",
  "issueDate": "2018-07-01",
  "plateNumB": "Yuexxxxx",
  "record": "441xxxxxx3",
  "passengersNum": "7 persons",
  "totalQuality": "2700kg",
  "prepareQuality": "1995kg"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "The system is busy. Please try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect when obtaining the access_token, or the access_token is invalid. Developers should verify the correctness of the AppSecret or ensure that the API is being called for the correct Official Account."
  },
  {
    "Error Code": "101000",
    "Error Description": "invalid image url",
    "Solution": ""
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
