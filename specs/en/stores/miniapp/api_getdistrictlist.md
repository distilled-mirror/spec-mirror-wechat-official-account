# Retrieve Province/City/District Information

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getdistrictlist

This interface is used to retrieve province, city, and district information.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/wxa/get_district?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 8-10, 13, 37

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

None

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "status",
    "Type": "number",
    "Description": "Status code"
  },
  {
    "Parameter": "message",
    "Type": "string",
    "Description": "Status description"
  },
  {
    "Parameter": "data_version",
    "Type": "string",
    "Description": "Data version"
  },
  {
    "Parameter": "result",
    "Type": "objarray",
    "Description": "Data content. This array is a two-dimensional array representing province, city, and district information respectively."
  }
]
```

">

### Res.result(Array) `Object Payload`

Data content. This array is a two-dimensional array representing province, city, and district information respectively.

```json
[
  {
    "Parameter": "id",
    "Type": "string",
    "Description": "Region ID, also referred to as districtid."
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Description": "Abbreviated name of the province, city, or district."
  },
  {
    "Parameter": "fullname",
    "Type": "string",
    "Description": "Full name of the province, city, or district."
  },
  {
    "Parameter": "pinyin",
    "Type": "array",
    "Description": "Pinyin list for the province, city, or district."
  },
  {
    "Parameter": "location",
    "Type": "object",
    "Description": "Coordinates"
  },
  {
    "Parameter": "cidx",
    "Type": "numarray",
    "Description": "IDs of all subordinate regions. You can use these IDs to retrieve subordinate regions."
  }
]
```

__location">

### Res.result(Array).location `Object Payload`

Coordinates

```json
[
  {
    "Parameter": "lat",
    "Type": "string",
    "Description": "Latitude coordinate"
  },
  {
    "Parameter": "lng",
    "Type": "string",
    "Description": "Longitude coordinate"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{}
```

Response Example

``` json
{
"status": 0,
"message": "query ok",
"data_version": "20170510",
"result": [
    [{
      "id": "440000",
      "name": "Guangdong",
      "fullname": "Guangdong Province",
      "pinyin": [ "guang", "dong"],
      "location": {
        "lat": 23.13171,
        "lng": 113.26627
      },
      "cidx": [246,266]
    }],
    [{
      "id": "440100",
      "name": "Guangzhou",
      "fullname": "Guangzhou City",
      "pinyin": [ "guang","zhou" ],
      "location": {
        "lat": 23.12908,
        "lng": 113.26436
      },
      "cidx": [1667,1677]
    }],
    [{
      "id": "440105",
      "fullname": "Haizhu District",
      "location": {
        "lat": 23.08331,
        "lng": 113.3172
      }
    },{
      "id": "440106",
      "fullname": "Tianhe District",
      "location": {
        "lat": 23.12463,
        "lng": 113.36199
      }
    }]
  ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret used to retrieve the access_token is incorrect, or the access_token is invalid. Please verify the correctness of the AppSecret, or ensure that the interface is being called for the appropriate Official Account."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "✔",
    "Official Account": "✔",
    "Service Account": "✔"
  }
]
```

- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
