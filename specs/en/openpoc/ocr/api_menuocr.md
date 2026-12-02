# Menu Recognition

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: menuOcr

This API is used to recognize paper menus.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cv/ocr/menu?access_token=ACCESS_TOCKEN&img_url=ENCODE_URL
```

### Cloud Call

- This API does not support cloud call.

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
    "Description": "URL of the image to be detected. If this parameter is provided, the img parameter is not required."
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
    "Description": "Image file. File size limit: less than 2MB."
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
    "Parameter": "content",
    "Type": "object",
    "Description": "Recognized information"
  }
]
```

### Res.content `Object Payload`

Recognized information

```json
[
  {
    "Parameter": "menu_items",
    "Type": "objarray",
    "Description": "List of menu items"
  }
]
```

">

### Res.content.menu_items(Array) `Object Payload`

List of menu items

```json
[
  {
    "Parameter": "name",
    "Type": "string",
    "Description": "Menu item name"
  },
  {
    "Parameter": "price",
    "Type": "number",
    "Description": "Price"
  }
]
```

## 4. Notes

This API is not yet integrated into the Service Platform and does not currently support paid purchases.

## 5. Code Example

### 5.1 File Upload Request

Request Example

``` bash
curl -F 'img=@test.jpg' "https://api.weixin.qq.com/cv/ocr/menu?access_token=ACCESS_TOCKEN" 
```

Response Example

``` json
{
    "errcode": 0, 
    "errmsg": "ok", 
    "content": "{\"menu_items\": [{\"name\": \"Soy Sauce Duck\", \"price\": 48.0}, {\"name\": \"Lobster\", \"price\": 80.0}, {\"name\": \"Sesame Duck Blocks\", \"price\": 48.0}, {\"name\": \"Mantis Shrimp\", \"price\": 70.0}, {\"name\": \"Spicy Duck Feet (Signature)\", \"price\": 46.0}, {\"name\": \"Manila Clams\", \"price\": 30.0}, {\"name\": \"Small Duck Wings\", \"price\": 46.0}, {\"name\": \"Duck Intestine\", \"price\": 40.0}, {\"name\": \"Mildly Spicy Large Duck Feet\", \"price\": 43.0}, {\"name\": \"Eight Treasures\", \"price\": 10.0}, {\"name\": \"Large Duck Wings\", \"price\": 43.0}, {\"name\": \"Qianye Tofu\", \"price\": 10.0}, {\"name\": \"Duck Neck\", \"price\": 35.0}, {\"name\": \"Edamame\", \"price\": 15.0}, {\"name\": \"Duck Clavicle\", \"price\": 35.0}, {\"name\": \"Snails\", \"price\": 15.0}, {\"name\": \"Crab Feet (Signature)\", \"price\": 55.0}, {\"name\": \"Lotus Root Slices\", \"price\": 15.0}, {\"name\": \"Squid Tentacles\", \"price\": 70.0}, {\"name\": \"Dried Bamboo Shoots\", \"price\": 15.0}, {\"name\": \"Duck Chin\", \"price\": 70.0}, {\"name\": \"Duck Head\", \"price\": 5.0}, {\"name\": \"Boneless Duck Feet\", \"price\": 70.0}, {\"name\": \"Chili Sauce\", \"price\": 10.0}, {\"name\": \"Duck Tongue\", \"price\": 138.0}, {\"name\": \"Peanuts\", \"price\": 5.0}, {\"name\": \"Duck Gizzard\", \"price\": 55.0}, {\"name\": \"Dried Radish\", \"price\": 12.0}, {\"name\": \"Beef Skewers\", \"price\": 65.0}, {\"name\": \"Salted Vegetables\", \"price\": 12.0}]}"
}
```

### 5.2 Upload via Link Request

Request Example

``` bash
curl "https://api.weixin.qq.com/cv/ocr/menu?img_url=ENCODE_URL&access_token=ACCESS_TOCKEN"
```

Response Example

``` json
{
    "errcode": 0, 
    "errmsg": "ok", 
    "content": "{\"menu_items\": [{\"name\": \"Soy Sauce Duck\", \"price\": 48.0}, {\"name\": \"Lobster\", \"price\": 80.0}, {\"name\": \"Sesame Duck Blocks\", \"price\": 48.0}, {\"name\": \"Mantis Shrimp\", \"price\": 70.0}, {\"name\": \"Spicy Duck Feet (Signature)\", \"price\": 46.0}, {\"name\": \"Manila Clams\", \"price\": 30.0}, {\"name\": \"Small Duck Wings\", \"price\": 46.0}, {\"name\": \"Duck Intestine\", \"price\": 40.0}, {\"name\": \"Mildly Spicy Large Duck Feet\", \"price\": 43.0}, {\"name\": \"Eight Treasures\", \"price\": 10.0}, {\"name\": \"Large Duck Wings\", \"price\": 43.0}, {\"name\": \"Qianye Tofu\", \"price\": 10.0}, {\"name\": \"Duck Neck\", \"price\": 35.0}, {\"name\": \"Edamame\", \"price\": 15.0}, {\"name\": \"Duck Clavicle\", \"price\": 35.0}, {\"name\": \"Snails\", \"price\": 15.0}, {\"name\": \"Crab Feet (Signature)\", \"price\": 55.0}, {\"name\": \"Lotus Root Slices\", \"price\": 15.0}, {\"name\": \"Squid Tentacles\", \"price\": 70.0}, {\"name\": \"Dried Bamboo Shoots\", \"price\": 15.0}, {\"name\": \"Duck Chin\", \"price\": 70.0}, {\"name\": \"Duck Head\", \"price\": 5.0}, {\"name\": \"Boneless Duck Feet\", \"price\": 70.0}, {\"name\": \"Chili Sauce\", \"price\": 10.0}, {\"name\": \"Duck Tongue\", \"price\": 138.0}, {\"name\": \"Peanuts\", \"price\": 5.0}, {\"name\": \"Duck Gizzard\", \"price\": 55.0}, {\"name\": \"Dried Radish\", \"price\": 12.0}, {\"name\": \"Beef Skewers\", \"price\": 65.0}, {\"name\": \"Salted Vegetables\", \"price\": 12.0}]}"
}
````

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
    "Solution": "The image size exceeds the limit. resp_type = 0: 2MB, resp_type = 1: 10MB.\n<<<END"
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
