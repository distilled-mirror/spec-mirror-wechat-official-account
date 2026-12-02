# Create a store on the map

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: createnewpoid

This API is used to create a store on Tencent Maps.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/wxa/create_map_poi?access_token=ACCESS_TOKEN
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

```json
[
  {
    "Parameter": "name",
    "Type": "string",
    "Required": "Yes",
    "Description": "Name"
  },
  {
    "Parameter": "longitude",
    "Type": "string",
    "Required": "Yes",
    "Description": "Longitude"
  },
  {
    "Parameter": "latitude",
    "Type": "string",
    "Required": "Yes",
    "Description": "Latitude"
  },
  {
    "Parameter": "province",
    "Type": "string",
    "Required": "Yes",
    "Description": "Province"
  },
  {
    "Parameter": "city",
    "Type": "string",
    "Required": "Yes",
    "Description": "City"
  },
  {
    "Parameter": "district",
    "Type": "string",
    "Required": "Yes",
    "Description": "District"
  },
  {
    "Parameter": "address",
    "Type": "string",
    "Required": "Yes",
    "Description": "Detailed address"
  },
  {
    "Parameter": "category",
    "Type": "string",
    "Required": "Yes",
    "Description": "Category, e.g., Food & Drink: Chinese Restaurant"
  },
  {
    "Parameter": "telephone",
    "Type": "string",
    "Required": "Yes",
    "Description": "Phone number. Multiple numbers can be provided, separated by semicolons. Example: 010-6666666-111; 010-6666666; 010-6666666-222"
  },
  {
    "Parameter": "photo",
    "Type": "string",
    "Required": "Yes",
    "Description": "URL of the store image"
  },
  {
    "Parameter": "license",
    "Type": "string",
    "Required": "Yes",
    "Description": "URL of the business license"
  },
  {
    "Parameter": "introduct",
    "Type": "string",
    "Required": "Yes",
    "Description": "Description"
  },
  {
    "Parameter": "districtid",
    "Type": "string",
    "Required": "Yes",
    "Description": "ID returned by the Tencent Maps API for province, city, and district information"
  },
  {
    "Parameter": "poi_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "If migrating a store, the poi_id field is required."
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
    "Parameter": "data",
    "Type": "object",
    "Description": "Data"
  }
]
```

### Res.data `Object Payload`

Data

```json
[
  {
    "Parameter": "base_id",
    "Type": "number",
    "Description": "ID of the review ticket"
  },
  {
    "Parameter": "rich_id",
    "Type": "number",
    "Description": "-"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "name": "hardenzhang",
  "longitude": "113.323753357",
  "latitude": "23.0974903107",
  "province": "Guangdong Province",
  "city": "Guangzhou City",
  "district": "Haizhu District",
  "address": "TIT",
  "category": "Category 1:Category 2",
  "telephone": "12345678901",
  "photo": "http://mmbiz.qpic.cn/mmbiz_png/tW66AWE2K6ECFPcyAcIZTG8RlcR0sAqBibOm8gao5xOoLfIic9ZJ6MADAktGPxZI7MZLcadZUT36b14NJ2cHRHA/0?wx_fmt=png",
  "license": "http://mmbiz.qpic.cn/mmbiz_png/tW66AWE2K6ECFPcyAcIZTG8RlcR0sAqBibOm8gao5xOoLfIic9ZJ6MADAktGPxZI7MZLcadZUT36b14NJ2cHRHA/0?wx_fmt=png",
  "introduct": "test",
  "districtid": "440105",
}
```

Response Example

``` json
{
  "error": null, //Indicates the cause of the error
  "data": {
    "base_id": 42160,
    "rich_id": 42010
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
    "Solution": "The AppSecret was incorrect when obtaining the access_token, or the access_token is invalid. Developers should carefully verify the correctness of the AppSecret, or check whether the API is being called for the correct Official Account."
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
