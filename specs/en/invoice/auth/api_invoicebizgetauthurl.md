# Get Authorization Page Link

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: invoicebizgetauthurl

This API is called by Merchant. Merchant passes parameters such as the order number and invoice platform identifier through this API to obtain the link to the authorization page. Display the authorization page to users within WeChat. Once a user clicks the "Receive Invoice" or "Request Invoice" button on the page, the authorization relationship between the order number and the user is established. Subsequently, the invoice platform can use this order number to request inserting the invoice card into the user's Wallet. WeChat will verify this authorization relationship to determine whether to allow the card insertion request.

The authorization page comes in three styles. Merchant can invoke different styles by passing different values for the `type` parameter. The authorization pages for each style are shown in the figure below:

![](https://mmbiz.qpic.cn/mmbiz_png/PiajxSqBRaEJsqKkSJGg4TEQxEQHwQQeO3CLqKtiakEH6icbLrg3Ay45zzb75Kutwia2g3hGK4uhbjRpdBx9Yd3yhw/0?wx_fmt=png)

The functions of the different authorization page styles are as follows:

type=0 (Request Invoice): Used when Merchant has already obtained the user's invoice header from other channels. Launching the authorization page initiates the invoicing process, and upon successful invoicing, the invoice is saved to the user's Wallet;

type=1 (Enter Header and Request Invoice): When invoking this type, the page displays the user's commonly used invoice headers stored in WeChat. This is used when Merchant has not collected the user's invoice header and wants to reduce the number of input steps for the user. Note that when using the post-payment invoicing business, only the type=1 type can be invoked.

type=2 (Receive Invoice): Used when Merchant has successfully issued the invoice. Launching the authorization page allows the user to collect and save the invoice to their Wallet.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/card/invoice/getauthurl?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 26

- After the service provider obtains one of the permission set authorizations, it can use [authorizer_access_token](/doc/oplatform/developers/dev/AuthorizerAccessToken.en.md) to call on behalf of Merchant, for details please refer to [Third-party Call](/doc/oplatform/Third-party_Platforms/2.0/Before_Develop/call_interface.en.md) documentation.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Example": "ACCESS_TOKEN",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "s_pappid",
    "Type": "string",
    "Required": "Yes",
    "Example": "wxabcd",
    "Description": "The identifier of the invoice platform in WeChat. Merchant needs to obtain this from the invoice platform."
  },
  {
    "Parameter": "order_id",
    "Type": "string",
    "Required": "Yes",
    "Example": "1234",
    "Description": "Order ID. The unique identifier for a single invoicing request within Merchant."
  },
  {
    "Parameter": "money",
    "Type": "number",
    "Required": "Yes",
    "Example": "11",
    "Description": "Order amount, in cents."
  },
  {
    "Parameter": "timestamp",
    "Type": "number",
    "Required": "Yes",
    "Example": "1474875876",
    "Description": "Timestamp"
  },
  {
    "Parameter": "source",
    "Type": "string",
    "Required": "Yes",
    "Example": "web",
    "Description": "Invoice source. app: Invoice from App; web: Invoice via WeChat H5; wxa: Mini Program Invoice; wap: Invoice via standard web page"
  },
  {
    "Parameter": "redirect_url",
    "Type": "string",
    "Required": "No",
    "Example": "https://mp.weixin.qq.com",
    "Description": "Redirect page after successful authorization. This field is only required when source is H5, guiding users to the next step in the process within WeChat. For app invoicing, since WeChat's authorization page is launched from an external app and automatically returns to the original app after authorization is complete, this field does not need to be filled in."
  },
  {
    "Parameter": "ticket",
    "Type": "string",
    "Required": "Yes",
    "Example": "tttt",
    "Description": "Authorization page ticket"
  },
  {
    "Parameter": "type",
    "Type": "number",
    "Required": "Yes",
    "Example": "1",
    "Description": "Authorization type. 0: Invoicing authorization; 1: Invoicing authorization with field input; 2: Invoice receipt authorization"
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
    "Description": "Error code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error message"
  },
  {
    "Parameter": "auth_url",
    "Type": "string",
    "Description": "Authorization link"
  },
  {
    "Parameter": "appid",
    "Type": "string",
    "Description": "Only present when source is wxa"
  }
]
```

## 4. Notes

The authorization page includes three styles, controlled by the type parameter

## 5. Code Example

Request Example

``` json
{
  "s_pappid": "wxabcd",
  "order_id": "1234",
  "money": 11,
  "timestamp": 1474875876,
  "source": "web",
  "redirect_url": "https://mp.weixin.qq.com",
  "ticket": "tttt",
  "type": 1
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "auth_url": "http://auth_url"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "access_token is invalid or not the most recently obtained access_token. Please verify the validity of the access_token.\n<<<END"
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "✔",
    "Service Account": "✔"
  }
]
```

- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
