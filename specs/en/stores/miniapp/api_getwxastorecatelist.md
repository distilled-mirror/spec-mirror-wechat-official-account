# Retrieve Store Mini Program Categories

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getwxastorecatelist

This API is used to retrieve first-level and second-level category information for Store Mini Program. The returned data includes category hierarchy and qualification requirements.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/wxa/get_merchant_category?access_token=ACCESS_TOKEN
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
    "Parameter": "all_category_info",
    "Type": "object",
    "Description": "Category Information"
  }
]
```

### Res.data.all_category_info `Object Payload`

Category Information

```json
[
  {
    "Parameter": "categories",
    "Type": "objarray",
    "Description": "Category List"
  }
]
```

">

### Res.data.all_category_info.categories(Array) `Object Payload`

Category List

```json
[
  {
    "Parameter": "id",
    "Type": "number",
    "Description": "Category ID"
  },
  {
    "Parameter": "level",
    "Type": "number",
    "Description": "Category level, first-level or second-level category"
  },
  {
    "Parameter": "sensitive_type",
    "Type": "number",
    "Description": "0 or 1. 0 indicates no special handling is required; 1 indicates that relevant certificates must be added when creating Store Mini Program for this category."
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
    "errcode": 0,
    "errmsg": "ok",
    "data": {
        "all_category_info": {
            "categories": [
                {
                    "id": 0,
                    "name": "root",
                    "level": 0,
                    "children": [
                        269,
                        278
                    ]
                },
                {
                    "id": 278,
                    "name": "Shopping",
                    "level": 1,
                    "father": 0,
                    "children": [
                        279,
                        280
                    ]
                },
                {
                    "id": 280,
                    "name": "Convenience Store",
                    "level": 2,
                    "father": 278,
                    "children": [],
                    "qualify": {
                        "exter_list": [
                            {
                                "inner_list": [
                                    {
                                        "name": "If food is involved, please provide the Food Business License or Hygiene License"
                                    }
                                ]
                            }
                        ]
                    },
                    "scene": 3,
                    "sensitive_type": 1
                }
            ]
        }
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
    "Solution": "System is busy. Please wait a moment and try again, developers."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret error when obtaining access_token, or access_token is invalid. Developers please verify the correctness of the AppSecret, or check if the API is being called for the appropriate Official Account."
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
