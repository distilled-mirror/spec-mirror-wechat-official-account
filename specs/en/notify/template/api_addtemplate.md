# Select Template

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: addTemplate

This API is used to add a template from the category template library or industry template library to obtain the template ID.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/template/api_add_template?access_token=ACCESS_TOKEN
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
    "Parameter": "template_id_short",
    "Type": "string",
    "Required": "Yes",
    "Example": "47123",
    "Description": "The ID of the template in the template library. Formats include \"TM**\" and \"OPENTMTM**\". For category templates, it is a pure numeric ID."
  },
  {
    "Parameter": "keyword_name_list",
    "Type": "array",
    "Required": "Yes",
    "Example": "[\"Time\",\"Location\",\"Amount\"]",
    "Description": "The keywords of the selected category template. Pass them in order. If it is empty, or if the keywords are not in the template library, the error code 40246 will be returned."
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
  },
  {
    "Parameter": "template_id",
    "Type": "string",
    "Description": "Template ID"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` bash
{
    "template_id_short":"47123",
    "keyword_name_list":["Time","Location","Amount"]
}
```

Response Example

``` json
 {
    "errcode":0,
    "errmsg":"ok",
    "template_id":"Doclyl5uP7Aciu-qZ7mJNPtWkbkYnWBWVja26EGbNyk"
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
    "Solution": "Incorrect AppSecret when obtaining access_token, or the access_token is invalid. Please verify the correctness of the AppSecret, or check if the API is being called for the appropriate Official Account."
  },
  {
    "Error Code": "40037",
    "Error Description": "invalid template_id",
    "Solution": "Invalid template_id."
  },
  {
    "Error Code": "40246",
    "Error Description": "invalid keyword_name_list",
    "Solution": "You must pass in a valid \u0000INLINECODE_3\u0000."
  },
  {
    "Error Code": "40247",
    "Error Description": "need new category template",
    "Solution": "Please use the category template library ID for adding."
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Certified Only)」 account type calls. Other account types cannot call unless otherwise specified.
