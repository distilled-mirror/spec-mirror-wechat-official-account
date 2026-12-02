# Retrieve Hourly Data for Graphic and Text Sharing

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getusersharehour

This API is used to retrieve hourly data for graphic and text sharing.

**Note: This API is no longer maintained. Please replace it with the new APIs listed below as soon as possible:**

[Retrieve Daily Reading Data for Published Content](api_getarticleread)

[Retrieve Daily Sharing Data for Published Content](api_getarticleshare)

[Retrieve Overview Summary Data for Published Content](api_getbizsummary)

[Retrieve Detailed Publishing Data for Published Content](api_getarticletotaldetail)

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getusersharehour?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.datacube.getUserShareHour

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 7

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
    "Parameter": "begin_date",
    "Type": "string",
    "Required": "Yes",
    "Example": "2023-01-01",
    "Description": "Start date (YYYY-MM-DD)"
  },
  {
    "Parameter": "end_date",
    "Type": "string",
    "Required": "Yes",
    "Example": "2023-01-01",
    "Description": "End date (maximum value is yesterday)"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "list",
    "Type": "objarray",
    "Description": "Data list"
  }
]
```

">

### Res.list(Array) `Object Payload`

Data list

```json
[
  {
    "Parameter": "ref_date",
    "Type": "string",
    "Description": "Date of the data, must be between begin_date and end_date"
  },
  {
    "Parameter": "ref_hour",
    "Type": "number",
    "Description": "Hour of the data"
  },
  {
    "Parameter": "share_user",
    "Type": "number",
    "Description": "Number of users who shared"
  },
  {
    "Parameter": "share_count",
    "Type": "number",
    "Description": "Number of times shared"
  },
  {
    "Parameter": "share_scene",
    "Type": "number",
    "Description": "Sharing scene: 1 represents sharing to friends, 2 represents Moments, 255 represents others"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "begin_date": "2014-12-08",
  "end_date": "2014-12-08"
}
```

Response Example

``` json
{ 
   "list": [ 
       { 
           "ref_date": "2014-12-07", 
           "ref_hour": 1200, 
           "share_scene": 1, 
           "share_count": 72, 
           "share_user": 4
       }
   ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System is busy. Developers are advised to try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret used to retrieve access_token is incorrect, or the access_token is invalid. Developers are advised to verify the correctness of the AppSecret or ensure they are calling the API for the appropriate official account."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "Certified Only",
    "Service Account": "Certified Only"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
