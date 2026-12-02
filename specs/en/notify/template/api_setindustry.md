# Set Industry Category

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: setIndustry

This API is used to modify the industry category of the account. After the industry category is modified, templates associated with the previous industry category will be deleted.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/template/api_set_industry?access_token=ACCESS_TOKEN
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

```json
[
  {
    "Parameter": "industry_id1",
    "Type": "string",
    "Required": "Yes",
    "Example": "1",
    "Description": "The industry category code for the Official Account template message."
  },
  {
    "Parameter": "industry_id2",
    "Type": "string",
    "Required": "Yes",
    "Example": "4",
    "Description": "The industry category code for the Official Account template message."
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
    "Description": "Error Description"
  }
]
```

## 4. Notes

The industry category can be modified once per month. The account can only use templates relevant to its current industry category.

**Industry Code Lookup**

| Main Industry | Sub-Industry | Code |
| --- | --- | --- |
| IT & Technology | Internet/E-Commerce | 1 |
| IT & Technology | IT Software & Services | 2 |
| IT & Technology | IT Hardware & Devices | 3 |
| IT & Technology | Electronic Technology | 4 |
| IT & Technology | Telecommunications & Carriers | 5 |
| IT & Technology | Online Gaming | 6 |
| Financial Services | Banking | 7 |
| Financial Services | Funds, Asset Management, Trusts | 8 |
| Financial Services | Insurance | 9 |
| Food & Beverage | Food & Beverage | 10 |
| Hospitality & Travel | Hotels | 11 |
| Hospitality & Travel | Travel | 12 |
| Transportation & Warehousing | Express Delivery | 13 |
| Transportation & Warehousing | Logistics | 14 |
| Transportation & Warehousing | Warehousing | 15 |
| Education | Training | 16 |
| Education | Schools & Universities | 17 |
| Government & Public Services | Academic Research | 18 |
| Government & Public Services | Traffic Police | 19 |
| Government & Public Services | Museums | 20 |
| Government & Public Services | Non-profit Public Service Organizations | 21 |
| Medical & Healthcare | Pharmaceutical & Medical Care | 22 |
| Medical & Healthcare | Nursing & Beauty | 23 |
| Medical & Healthcare | Health & Hygiene | 24 |
| Transportation | Automobiles | 25 |
| Transportation | Motorcycles | 26 |
| Transportation | Trains | 27 |
| Transportation | Aviation | 28 |
| Real Estate | Construction | 29 |
| Real Estate | Property Management | 30 |
| Consumer Goods | Consumer Goods | 31 |
| Business Services | Legal | 32 |
| Business Services | Expositions & Conferences | 33 |
| Business Services | Intermediary Services | 34 |
| Business Services | Certification | 35 |
| Business Services | Auditing | 36 |
| Culture, Sports & Entertainment | Media | 37 |
| Culture, Sports & Entertainment | Sports | 38 |
| Culture, Sports & Entertainment | Entertainment & Leisure | 39 |
| Printing | Printing | 40 |
| Other | Other | 41 |

## 5. Code Example

Request Example

``` json
{
  "industry_id1": "1",
  "industry_id2": "4"
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Certified Only)」 account type calls. Other account types cannot call unless otherwise specified.
