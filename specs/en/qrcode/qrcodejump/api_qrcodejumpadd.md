# Add or modify QR code rules

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: qrcodeJumpAdd

This API is used to add or modify QR code rules.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/wxopen/qrcodejumpadd?access_token=ACCESS_TOKEN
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
    "Parameter": "prefix",
    "Type": "string",
    "Required": "Yes",
    "Example": "http://weixin.qq.com/q/kZgfwMTm72Wxxxx",
    "Description": "QR code rule."
  },
  {
    "Parameter": "appid",
    "Type": "string",
    "Required": "Yes",
    "Example": "wxxxxxx",
    "Description": "The \u0000INLINECODE_2\u0000 of the Mini Program to jump to after scanning the Service Account QR code. This parameter is only required when adding or modifying a rule for \"Opening Mini Program by scanning a Service Account QR code.\""
  },
  {
    "Parameter": "path",
    "Type": "string",
    "Required": "Yes",
    "Example": "pages/index/index",
    "Description": "Mini Program feature page."
  },
  {
    "Parameter": "is_edit",
    "Type": "number",
    "Required": "Yes",
    "Example": "0",
    "Description": "Edit flag. 0 indicates adding a new QR code rule, 1 indicates modifying an existing QR code rule (Note: Published rules do not support modification)."
  },
  {
    "Parameter": "open_version",
    "Type": "number",
    "Required": "Yes",
    "Example": "-",
    "Description": "Testing scope.\n1 indicates the development version (configuration only applies to developers); 2 indicates the beta version (configuration applies to administrators and testers); 3 indicates the release version (configuration applies to developers, administrators, and testers).\nThis parameter is only required when adding or modifying a rule for \"Opening Mini Program by scanning a standard QR code.\""
  },
  {
    "Parameter": "debug_url",
    "Type": "array",
    "Required": "No",
    "Example": "-",
    "Description": "Test links. Up to 5 complete QR code links for testing. These links must comply with the configured QR code rules.\nThis parameter is only required when adding or modifying a rule for \"Opening Mini Program by scanning a standard QR code.\""
  },
  {
    "Parameter": "permit_sub_rule",
    "Type": "number",
    "Required": "Yes",
    "Example": "-",
    "Description": "Whether to exclusively occupy all sub-rules matching the QR code prefix matching rule. 1 indicates non-exclusive, 2 indicates exclusive. [View detailed rules](/miniprogram/introduction/qrcode.en.md).\nThis parameter is only required when adding or modifying a rule for \"Opening Mini Program by scanning a standard QR code.\""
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
  }
]
```

## 4. Notes

### Invocation Notes
- This API is used to add or modify QR code rules. It applies to adding or modifying rules for "Opening Mini Program by scanning a standard QR code" as well as rules for "Opening Mini Program by scanning a Service Account QR code."
- If you are adding or modifying a rule for "Opening Mini Program by scanning a standard QR code," the relevant parameters are `prefix`, `permit_sub_rule`, `path`, `open_version`, `debug_url`, and `is_edit`.
- If you are adding or modifying a rule for "Opening Mini Program by scanning a Service Account QR code," the relevant parameters are `prefix`, `appid`, `path`, and `is_edit`. Please refer to the documentation below for details.

### Service Account Invocation Notes

- For a Service Provider to invoke this API, the Service Account must first authorize the Service Provider with the permission set where `id` is 3 ([Permission Set](/doc/oplatform/Third-party_Platforms/2.0/product/offical_account_authority.en.md)). Otherwise, an error code 61007 will occur. Refer to the [Troubleshooting Guide](/doc/oplatform/Third-party_Platforms/2.0/troubleshooting/third_party_authority_instructions_troubleshooting.en.md).
- The Service Account must associate with Mini Program before invoking this API. If the Service Account has not yet associated with Mini Program, you can associate it via the Associate Mini Program ([linkMiniprogram](/doc/oplatform/openApi/ams/percentage/api_getshareratio.en.md)) API or by navigating to "Official Account Management [Backend](https://mp.weixin.qq.com/) - Services - Mini Program Management" in the backend to associate Mini Program.

# Other Notes
- Regardless of whether the standard QR code rule is published or not, when developers/testers/administrators scan the QR code corresponding to the `debug_url`, the behavior of opening the development, beta, or release version will be determined by the `open_version` parameter.

## 5. Code Example

### 5.1 Add or modify a rule for "Opening Mini Program by scanning a standard QR code."

Request Example

``` json
{
  "prefix": "https://weixin.qq.com/qrcodejump",
  "permit_sub_rule": 1,
  "path": "pages/index/index",
  "open_version": 1,
  "debug_url": [
    "https://weixin.qq.com/qrcodejump?a=1",
    "https://weixin.qq.com/qrcodejump?a=2"
  ],
  "is_edit": 0
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

### 5.2 Add or modify a rule for "Opening Mini Program by scanning a Service Account QR code."

Request Example

``` json
{
  "prefix": "http://weixin.qq.com/q/kZgfwMTm72Wxxxx",
  "appid": “wxxxxxx”,
  "path": "pages/index/index",
  "is_edit": 0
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
    "Error Code": "-1",
    "Error Description": "System is busy",
    "Solution": "Please try again"
  },
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret is incorrect when obtaining \u0000INLINECODE_17\u0000, or \u0000INLINECODE_18\u0000 is invalid. Developers should carefully verify the correctness of the AppSecret or check whether the API is being called for the correct Official Account."
  },
  {
    "Error Code": "40097",
    "Error Description": "invalid args",
    "Solution": "Published rules do not support modification"
  },
  {
    "Error Code": "40166",
    "Error Description": "invalid appid",
    "Solution": "Invalid \u0000INLINECODE_19\u0000 parameter"
  },
  {
    "Error Code": "44990",
    "Error Description": "API request too fast",
    "Solution": "Exceeds 5 requests per second"
  },
  {
    "Error Code": "85066",
    "Error Description": "Invalid link",
    "Solution": "Verify the validity of the link"
  },
  {
    "Error Code": "85068",
    "Error Description": "test url is not the sub  prefix",
    "Solution": "Test link is not a sub-link"
  },
  {
    "Error Code": "85069",
    "Error Description": "check confirm file fail",
    "Solution": "File verification failed"
  },
  {
    "Error Code": "85070",
    "Error Description": "URL is on the blacklist",
    "Solution": "Personal-type Mini Program cannot configure QR code rules"
  },
  {
    "Error Code": "85071",
    "Error Description": "Duplicate link",
    "Solution": "Do not add duplicates"
  },
  {
    "Error Code": "85072",
    "Error Description": "Link is already in use",
    "Solution": "Check link ownership"
  },
  {
    "Error Code": "85073",
    "Error Description": "Rule limit reached",
    "Solution": "Prefix limit reached"
  },
  {
    "Error Code": "85075",
    "Error Description": "Personal Mini Program restriction",
    "Solution": "Cannot set rules"
  },
  {
    "Error Code": "85076",
    "Error Description": "check ICP fail",
    "Solution": "ICP check failed"
  },
  {
    "Error Code": "886001",
    "Error Description": "System is busy",
    "Solution": "Please try again"
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Certified Only)」 account type calls. Other account types cannot call unless otherwise specified.
