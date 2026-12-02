# Retrieve Industry Information

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getIndustry

This API allows you to retrieve the industry information configured for an account.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/cgi-bin/template/get_industry?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 7, 100-101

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
    "Parameter": "primary_industry",
    "Type": "object",
    "Description": "The primary industry configured for the account."
  },
  {
    "Parameter": "secondary_industry",
    "Type": "object",
    "Description": "The secondary industry configured for the account."
  }
]
```

### Res.primary_industry `Object Payload`

The primary industry configured for the account.

```json
[
  {
    "Parameter": "first_class",
    "Type": "string",
    "Description": "Level 1 category"
  },
  {
    "Parameter": "second_class",
    "Type": "string",
    "Description": "Level 2 category"
  }
]
```

### Res.secondary_industry `Object Payload`

The secondary industry configured for the account.

```json
[
  {
    "Parameter": "first_class",
    "Type": "string",
    "Description": "Level 1 category"
  },
  {
    "Parameter": "second_class",
    "Type": "string",
    "Description": "Level 2 category"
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
  "primary_industry": {
    "first_class": "Transportation & Warehousing",
    "second_class": "Express Delivery"
  },
  "secondary_industry": {
    "first_class": "IT Technology",
    "second_class": "Internet | E-Commerce"
  }
}
```

## 6. Error Codes

This API has no special error codes, please refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

## 7. Applicable Scope

This API supports 「Service Account (Certified Only)」 account type calls. Other account types cannot call unless otherwise specified.
