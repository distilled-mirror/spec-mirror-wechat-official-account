# Search Store Map Information

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: poilistsearch

This API is used to search for store map information.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/wxa/search_map_poi?access_token=ACCESS_TOKEN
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
    "Parameter": "districtid",
    "Type": "number",
    "Required": "Yes",
    "Description": "Corresponds to the **id** field in the [Fetch Province, City, and District Information API]."
  },
  {
    "Parameter": "keyword",
    "Type": "string",
    "Required": "Yes",
    "Description": "Search keyword."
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
    "Description": "Map information"
  }
]
```

### Res.data `Object Payload`

Map information

```json
[
  {
    "Parameter": "item",
    "Type": "objarray",
    "Description": "Information array"
  }
]
```

">

### Res.data.item(Array) `Object Payload`

Information array

```json
[
  {
    "Parameter": "branch_name",
    "Type": "string",
    "Description": "Store name"
  },
  {
    "Parameter": "address",
    "Type": "string",
    "Description": "Address description"
  },
  {
    "Parameter": "longitude",
    "Type": "number",
    "Description": "Longitude"
  },
  {
    "Parameter": "latitude",
    "Type": "number",
    "Description": "Latitude"
  },
  {
    "Parameter": "telephone",
    "Type": "string",
    "Description": "Phone number"
  },
  {
    "Parameter": "category",
    "Type": "string",
    "Description": "Category"
  },
  {
    "Parameter": "sosomap_poi_uid",
    "Type": "string",
    "Description": "Map point ID"
  },
  {
    "Parameter": "data_supply",
    "Type": "number",
    "Description": "Map data"
  },
  {
    "Parameter": "pic_urls",
    "Type": "array",
    "Description": "List of store images"
  },
  {
    "Parameter": "card_id_list",
    "Type": "array",
    "Description": "List of store coupons"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "districtid":440105,
  "keyword":"x"
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "data": {
    "item": [{
      "branch_name": "X-MAX Factory",
      "address": "No. 172-174 Yi'an Road, Haizhu District, Guangzhou City, Guangdong Province, Yi'an Garden, 2nd and 3rd Floor (Zhonghai Mingdu)",
      "longitude": 113.274810791,
      "latitude": 23.1088695526,
      "telephone": " 020-89190388",
      "category": "Sports & Fitness: Fitness Center",
      "sosomap_poi_uid": "2708071440732747189",
      "data_supply": 2,
      "pic_urls": [],
      "card_id_list": []
    }]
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
    "Solution": "The AppSecret is incorrect when retrieving the access_token, or the access_token is invalid. Please carefully verify the correctness of the AppSecret, or check whether you are calling the API for the correct Official Account."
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
