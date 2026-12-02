# Retrieve the list of selected templates

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getAllTemplates

This API is used to retrieve all templates that have been added to the account.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/cgi-bin/template/get_all_private_template?access_token=ACCESS_TOKEN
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
    "Parameter": "template_list",
    "Type": "objarray",
    "Description": "Template list"
  }
]
```

">

### Res.template_list(Array) `Object Payload`

Template list

```json
[
  {
    "Parameter": "template_id",
    "Type": "string",
    "Description": "Template ID"
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Description": "Template title"
  },
  {
    "Parameter": "primary_industry",
    "Type": "string",
    "Description": "Primary industry of the template"
  },
  {
    "Parameter": "deputy_industry",
    "Type": "string",
    "Description": "Secondary industry of the template"
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Description": "Template content"
  },
  {
    "Parameter": "example",
    "Type": "string",
    "Description": "Template example"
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
     "template_list": [{
      "template_id": "iPk5sOIt5X_flOVKn5GrTFpncEYTojx6ddbt8WYoV5s",
      "title": "Claim Bonus Reminder",
      "primary_industry": "IT Technology",
      "deputy_industry": "Internet | E-commerce",
      "content": "{ {result.DATA} }\n\nPrize Amount: { {withdrawMoney.DATA} }\nPrize Time: { {withdrawTime.DATA} }\nBank Info: { {cardInfo.DATA} }\nArrival Time: { {arrivedTime.DATA} }}",
      "example": "You have submitted your prize claim application\n\nPrize Amount: xxxx CNY\nPrize Time: 2013-10-10 12:22:22\nBank Info: xx Bank (Ending with xxxx)\nArrival Time: Expected to arrive at xxxxxx\n\nExpected to reach your bank card by xxxx"
   }]
}
```

## 6. Error Codes

This API has no special error codes, please refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

## 7. Applicable Scope

This API supports 「Service Account (Certified Only)」 account type calls. Other account types cannot call unless otherwise specified.
