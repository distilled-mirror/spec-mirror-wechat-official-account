# Retrieve Configured QR Code Rules

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: qrcodeJumpGet

This API is used to retrieve configured QR code rules.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/wxopen/qrcodejumpget?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 3, 18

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
    "Parameter": "appid",
    "Type": "string",
    "Required": "Yes",
    "Description": "The \u0000INLINECODE_2\u0000 of Mini Program. This parameter is required only when retrieving rules for \"Open Mini Program by Scanning a Service Account QR Code\"."
  },
  {
    "Parameter": "get_type",
    "Type": "number",
    "Required": "Yes",
    "Description": "Default value is 0. 0: Query the latest 10,000 entries (values 1 or 2 are recommended for large datasets); 1: Query by prefix; 2: Paginated query, returned in order of creation. This parameter is required only when retrieving rules for \"Open Mini Program by Scanning a Service Account QR Code\"."
  },
  {
    "Parameter": "prefix_list",
    "Type": "array",
    "Required": "No",
    "Description": "Prefix list for querying. Required if \u0000INLINECODE_3\u0000. Maximum 200 prefixes allowed. This parameter is required only when retrieving rules for \"Open Mini Program by Scanning a Service Account QR Code\"."
  },
  {
    "Parameter": "page_num",
    "Type": "number",
    "Required": "No",
    "Description": "Page number. Required if \u0000INLINECODE_4\u0000. Starts from 1. This parameter is required only when retrieving rules for \"Open Mini Program by Scanning a Service Account QR Code\"."
  },
  {
    "Parameter": "page_size",
    "Type": "number",
    "Required": "No",
    "Description": "Items per page. Required if \u0000INLINECODE_5\u0000. Maximum is 200. This parameter is required only when retrieving rules for \"Open Mini Program by Scanning a Service Account QR Code\"."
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
    "Parameter": "rule_list",
    "Type": "objarray",
    "Description": "List of QR code rule details"
  },
  {
    "Parameter": "qrcodejump_open",
    "Type": "number",
    "Description": "Whether the QR code redirect link setting is enabled"
  },
  {
    "Parameter": "list_size",
    "Type": "number",
    "Description": "Number of QR code rules"
  },
  {
    "Parameter": "qrcodejump_pub_quota",
    "Type": "number",
    "Description": "Remaining publications allowed this month"
  },
  {
    "Parameter": "total_count",
    "Type": "number",
    "Description": "Total number of QR code rules, used for pagination"
  }
]
```

">

### Res.rule_list(Array) `Object Payload`

List of QR code rule details

```json
[
  {
    "Parameter": "prefix",
    "Type": "string",
    "Description": "QR code rule details. Service Account QR code rules are filtered and not displayed."
  },
  {
    "Parameter": "path",
    "Type": "string",
    "Description": "Mini Program functional page."
  },
  {
    "Parameter": "state",
    "Type": "number",
    "Description": "Publication status flag. 1 indicates unpublished, 2 indicates published."
  },
  {
    "Parameter": "open_version",
    "Type": "number",
    "Description": "Test scope.\nThis parameter is returned only when retrieving rules for \"Open Mini Program by Scanning a Standard QR Code\".\n1 indicates Developer Version (configuration applies only to developers); 2 indicates Trial Version (configuration applies to administrators and testers); 3 indicates Release Version (configuration applies to developers, administrators, and testers).\nNote: Regardless of whether the Standard QR code rule is published, when developers/testers/administrators scan the QR code corresponding to \u0000INLINECODE_8\u0000, the version opened (Developer, Trial, or Release) is determined by \u0000INLINECODE_9\u0000."
  },
  {
    "Parameter": "debug_url",
    "Type": "array",
    "Description": "Test links (Optional). Up to 5 full QR code links for testing can be provided. These links must match the configured QR code rules. This parameter is returned only when retrieving rules for \"Open Mini Program by Scanning a Standard QR Code\"."
  }
]
```

## 4. Notes

### Usage

- This API is used to retrieve configured QR code rules. It applies to both retrieving rules for "Open Mini Program by Scanning a Standard QR Code" and retrieving rules for "Open Mini Program by Scanning a Service Account QR Code".
- To retrieve rules for "Open Mini Program by Scanning a Standard QR Code", no input parameters are required. You can invoke this API using the [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md) of Mini Program.
- To retrieve rules for "Open Mini Program by Scanning a Service Account QR Code", parameters such as `appid`, `get_type`, `prefix_list`, `page_num`, and `page_size` are required. For details, see the documentation below.

### Service Account Usage

- For a service provider to invoke this API to retrieve rules for "Open Mini Program by Scanning a Service Account QR Code", the Service Account must first authorize the service provider with the [Permission Set](/doc/oplatform/Third-party_Platforms/2.0/product/offical_account_authority.en.md) with ID 3. Otherwise, error code 61007 will be returned. See [Troubleshooting Guide](/doc/oplatform/Third-party_Platforms/2.0/troubleshooting/third_party_authority_instructions_troubleshooting.en.md).
- The Service Account must be associated with Mini Program before invoking this API. If the Service Account is not yet associated with Mini Program, it can be associated via the [linkMiniprogram](/doc/oplatform/openApi/ams/percentage/api_getshareratio.en.md) API or in the "WeChat Official Account Admin Console > Advertising and Services > Mini Program Management".

## 5. Code Example

### 5.1 Retrieve rules for "Open Mini Program by Scanning a Standard QR Code"

Request Example

``` json
{
  "appid": "wx1234567890abcdef",
  "get_type": 1,
  "prefix_list": [
    "https://weixin.qq.com/qrcodejump"
  ]
}
```

Response Example

```json
{
  "errcode": 0,
  "errmsg": "ok",
  "rule_list": [
    {
      "prefix": "https://weixin.qq.com/qrcodejump",
      "open_version": 1,
      "state": 1,
      "permit_sub_rule": 1,
      "path": "pages / index / index ",
      "debug_url": [
        "https://weixin.qq.com/qrcodejump?a=1",
        "https://weixin.qq.com/qrcodejump?a=1",
        "https://weixin.qq.com/qrcodejump?a=2",
        "https: //weixin.qq.com/qrcodejump?a=2"
      ]
    },
    {
      "prefix": "https://weixin.qq.com/qrcodejumptest",
      "open_version": 1,
      "state": 1,
      "permit_sub_rule": 1,
      "path": "pages/index/index",
      "debug_url": [
        "https://weixin.qq.com/qrcodejumptest?a=1",
        "https://weixin.qq.com/qrcodejumptest?a=1",
        "https://weixin.qq.com/qrcodejumptest?a=2",
        "https: //weixin.qq.com/qrcodejumptest?a=2"
      ]
    }
  ],
  "qrcodejump_open": 0,
  "list_size": 2,
  "qrcodejump_pub_quota": 20,
  "total_count": 3
}
```

### 5.2 Retrieve rules for "Open Mini Program by Scanning a Service Account QR Code"

Request Example

``` json
{
  "appid": "wx1234567890abcdef",
  "get_type": 1,
  "prefix_list": [
    "https://weixin.qq.com/qrcodejump"
  ]
}
```

Response Example

```json
{
  "errcode": 0,
  "errmsg": "ok",
  "rule_list": [
    {
      "prefix": "https://weixin.qq.com/qrcodejump",
      "state": 1,
      "path": "pages/index/index"
    },
    {
      "prefix": "https://weixin.qq.com/qrcodejumptest",
      "state": 1,
      "path": "pages/index/index"
    }
  ],
  "qrcodejump_open": 0,
  "list_size": 2,
  "qrcodejump_pub_quota": 20,
  "total_count": 10
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System busy, please try again later"
  },
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Incorrect AppSecret when obtaining access_token, or the access_token is invalid. Please verify the correctness of the AppSecret or ensure that the API is being called for the correct Official Account."
  },
  {
    "Error Code": "40097",
    "Error Description": "Invalid parameters",
    "Solution": "Request parameter error"
  },
  {
    "Error Code": "40166",
    "Error Description": "invalid appid",
    "Solution": "Invalid \u0000INLINECODE_15\u0000 parameter"
  },
  {
    "Error Code": "44990",
    "Error Description": "API request rate too high",
    "Solution": "Exceeds frequency limit of 5 times/second"
  },
  {
    "Error Code": "85075",
    "Error Description": "can not access",
    "Solution": "Individual type Mini Program cannot configure QR code rules"
  },
  {
    "Error Code": "886001",
    "Error Description": "System busy",
    "Solution": "Please retry"
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Certified Only)」 account type calls. Other account types cannot call unless otherwise specified.
