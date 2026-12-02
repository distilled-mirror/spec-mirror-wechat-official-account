# Retrieve Public Templates by Category

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getPubNewTemplatetitles

This API is used to retrieve public templates available under the account's category. You can select and use a template from the returned list.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/wxaapi/newtmpl/getpubtemplatetitles?access_token=ACCESS_TOKEN&ids=IDS&start=START&limit=LIMIT
```

### Cloud Call

- Call Method: officialAccount.newtmpl.getPubTemplateTitles

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 18, 89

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
  },
  {
    "Parameter": "ids",
    "Type": "string",
    "Required": "Yes",
    "Description": "Category IDs. Separate multiple IDs with commas."
  },
  {
    "Parameter": "start",
    "Type": "number",
    "Required": "Yes",
    "Description": "Pagination parameter. Specifies the starting index. Counting starts from 0."
  },
  {
    "Parameter": "limit",
    "Type": "number",
    "Required": "Yes",
    "Description": "Pagination parameter. Specifies the number of records to retrieve. Maximum value is 30."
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
    "Description": "Error code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error message"
  },
  {
    "Parameter": "count",
    "Type": "number",
    "Description": "Total number of template titles in the list"
  },
  {
    "Parameter": "data",
    "Type": "objarray",
    "Description": "List of template titles"
  }
]
```

">

### Res.data(Array) `Object Payload`

List of template titles

```json
[
  {
    "Parameter": "tid",
    "Type": "number",
    "Description": "Template title ID"
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Description": "Template title"
  },
  {
    "Parameter": "type",
    "Type": "number",
    "Description": "Template type. 2 indicates one-time subscription, and 3 indicates long-term subscription."
  },
  {
    "Parameter": "categoryId",
    "Type": "number",
    "Description": "Category ID of the template"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` bash
https://api.weixin.qq.com/wxaapi/newtmpl/getpubtemplatetitles?access_token=ACCESS_TOKEN&ids="2,616"&start=0&limit=1
```

Response Example

``` json
{
   "errcode": 0,
   "errmsg": "ok",
   "count": 55,
   "data": [
       {
           "tid": 99,
           "title": "Payment Success Notification",
           "type": 2,
           "categoryId": "616"
       }
   ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "404",
    "Error Description": "404 not found",
    "Solution": "Please check if the calling method is correct [GET|POST]"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Incorrect AppSecret when obtaining access_token, or invalid access_token. Developers should carefully verify the correctness of the AppSecret, or check if the API is being called for the correct Official Account."
  },
  {
    "Error Code": "200001",
    "Error Description": "System error",
    "Solution": "Please try again later"
  },
  {
    "Error Code": "200016",
    "Error Description": "Incorrect \u0000INLINECODE_4\u0000 parameter",
    "Solution": ""
  },
  {
    "Error Code": "200017",
    "Error Description": "Incorrect \u0000INLINECODE_5\u0000 parameter",
    "Solution": ""
  },
  {
    "Error Code": "200018",
    "Error Description": "Missing category IDs",
    "Solution": ""
  },
  {
    "Error Code": "200019",
    "Error Description": "Invalid category IDs",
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
    "Service Account": "Certified Only",
    "Mini Game": "✔"
  }
]
```

- ✔：This account type can call this API。
- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
