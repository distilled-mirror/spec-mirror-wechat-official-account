# Download Fee Payment Statement

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: nontaxdownloadbill

This interface is used to download the fee payment statement. Please pull the data after 6:00 AM every day.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/nontax/downloadbill?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API does not support third-party platform calls.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md)"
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
    "Description": "appid"
  },
  {
    "Parameter": "mch_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Merchant ID"
  },
  {
    "Parameter": "bill_date",
    "Type": "string",
    "Required": "Yes",
    "Description": "Statement date, format: 20170903"
  },
  {
    "Parameter": "bill_type",
    "Type": "string",
    "Required": "No",
    "Description": "ALL: Returns information for all orders on the day (default value); SUCCESS: Returns orders successfully paid on the day; REFUND: Returns orders refunded on the day"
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
    "Description": "Return code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Return code description"
  }
]
```

## 4. Notes

On success, the data is returned in the format of a CSV text table. The first line is the header, and the subsequent lines contain the corresponding field content (specific fields may be added or removed; refer to the actual return value).

The first line is the header, which varies depending on the type of statement requested for download (determined by `bill_type`). Currently, there are:

1. All orders for the day
```
Transaction Time, Official Account ID, Merchant ID, Sub Merchant ID, WeChat Order No., Merchant Order No., User Identifier, Transaction Type, Transaction Status, Payment Bank, Currency Type, Total Amount, Enterprise Red Packet Amount, WeChat Refund Order No., Merchant Refund Order No., Refund Amount, Enterprise Red Packet Refund Amount, Refund Type, Refund Status, Product Name, Fee, Fee Rate, Administrative Division Code, Fee Payment Notice No. (or Platform Order No.), Collection Unit Code, Notice Type, Bank ID
```

2. Orders successfully paid on the day

```
Transaction Time, Official Account ID, Merchant ID, Sub Merchant ID, WeChat Order No., Merchant Order No., User Identifier, Transaction Type, Transaction Status, Payment Bank, Currency Type, Total Amount, Enterprise Red Packet Amount, WeChat Refund Order No., Merchant Refund Order No., Refund Amount, Enterprise Red Packet Refund Amount, Refund Type, Refund Status, Product Name, Fee, Fee Rate, Administrative Division Code, Fee Payment Notice No. (or Platform Order No.), Collection Unit Code, Notice Type, Bank ID
```

3. Orders refunded on the day

```
Transaction Time, Official Account ID, Merchant ID, Sub Merchant ID, WeChat Order No., Merchant Order No., User Identifier, Transaction Type, Transaction Status, Payment Bank, Currency Type, Total Amount, Enterprise Red Packet Amount, WeChat Refund Order No., Merchant Refund Order No., Refund Amount, Enterprise Red Packet Refund Amount, Refund Type, Refund Status, Product Name, Fee, Fee Rate, Administrative Division Code, Fee Payment Notice No. (or Platform Order No.), Collection Unit Code, Notice Type, Bank ID
Starting from the second line, these are data records. Each parameter is separated by a comma. A backtick (`) is added before each parameter, which is the character to the left of the standard keyboard number 1. The field order is consistent with the header.
The second-to-last line is the order statistics title, and the last line is the statistical data.
Total Transaction Count, Total Transaction Amount, Total Refund Amount, Total Enterprise Red Packet Refund Amount, Total Fee Amount
```

Example:
```
Transaction Time, Official Account ID, Merchant ID, Sub Merchant ID, WeChat Order No., Merchant Order No., User Identifier, Transaction Type, Transaction Status, Payment Bank, Currency Type, Total Amount, Enterprise Red Packet Amount, WeChat Refund Order No., Merchant Refund Order No., Refund Amount, Enterprise Red Packet Refund Amount, Refund Type, Refund Status, Product Name, Fee, Fee Rate, Administrative Division Code, Fee Payment Notice No. (or Platform Order No.), Collection Unit Code, Notice Type, Bank ID
`2017-06-01 15:33:10,`wxc971985892358997,`1800004561,`1900016021,`4004332001201706013698057350,`AQCA6cNHMa5QlD4KDJ7fvb6x3dZt,`oFkLxtyJswfbex9crZWHGDYG5NIw,`JSAPI,`SUCCESS,`CMB_CREDIT,`CNY,`0.01,`0.00,`0,`0,`0.00,`0.00,`,`,`Certificate Fee Payment,`0.00000,`0.00%,`440100,`17001122412,`000000,`1
`2017-06-01 15:44:30,`wxc971985892358997,`1800004561,`1900016021,`4004332001201706013704498976,`AQCAlxpOMa5QlD4KDJ7fvb6x3dZt,`oFkLxtyJswfbex9crZWHGDYG5NIw,`JSAPI,`SUCCESS,`CMB_CREDIT,`CNY,`0.01,`0.00,`0,`0,`0.00,`0.00,`,`,`Certificate Fee Payment,`0.00000,`0.00%,`440100,`17001122413,`000000,`1
Total Transaction Count, Total Transaction Amount, Total Refund Amount, Total Fee Amount
`2,`0.02,`0.0,`0
```

## 5. Code Example

Request Example

``` json
{
  "appid": "wx6cc9648de104270d",
  "mch_id": "1900016021",
  "bill_date": "20170925",
  "bill_type": "ALL",
}
```

Response Example

``` bash
CSV table file
Transaction Time, Official Account ID, Merchant ID, Sub Merchant ID, WeChat Order No., Merchant Order No., User Identifier, Transaction Type, Transaction Status, Payment Bank, Currency Type, Total Amount, Enterprise Red Packet Amount, WeChat Refund Order No., Merchant Refund Order No., Refund Amount, Enterprise Red Packet Refund Amount, Refund Type, Refund Status, Product Name, Fee, Fee Rate, Administrative Division Code, Fee Payment Notice No. (or Platform Order No.), Collection Unit Code, Notice Type, Bank ID
`2017-09-25 09:39:03,`wxc971985892358997,`1800004561,`1900016021,`4200000022201709254109017673,`AQAAc_FXW6_CCUtkDNP0Z7csEgVD,`,`JSAPI,`SUCCESS,`CFT,`CNY,`0.02,`0.00,`0,`0,`0.00,`0.00,`,`,`Guangdong Province Non-Tax WeChat Payment,`0.00000,`0.00%,`440000,`1713372142,`118610002,`1,`test_470690267
`2017-09-25 10:05:01,`wxc971985892358997,`1800004561,`1900016021,`4200000022201709254114686941,`AQCA7tdjW6-aAFhkDNP0Z7csEgVD,`,`JSAPI,`SUCCESS,`CFT,`CNY,`0.02,`0.00,`0,`0,`0.00,`0.00,`,`,`Guangdong Province Non-Tax WeChat Payment,`0.00000,`0.00%,`440000,`1713372144,`118610002,`1,`test_470690267
`2017-09-25 10:08:37,`wxc971985892358997,`1800004561,`1900016021,`4200000023201709254110290403,`AQCARHplW6-PTDcKDNP0Z7c4qUGm,`,`JSAPI,`SUCCESS,`CFT,`CNY,`0.02,`0.00,`0,`0,`0.00,`0.00,`,`,`Guangdong Province Non-Tax WeChat Payment,`0.00000,`0.00%,`440000,`1713372146,`118610002,`1,`test_470690267
`2017-09-25 10:22:18,`wxc971985892358997,`1800004561,`1900016021,`4200000010201709254114144003,`AQCAD8BrW68VlT4KDNP0Z7c4qUGm,`,`JSAPI,`SUCCESS,`CFT,`CNY,`0.02,`0.00,`0,`0,`0.00,`0.00,`,`,`Guangdong Province Non-Tax WeChat Payment,`0.00000,`0.00%,`440000,`1713372150,`118610002,`1,`test_470690267
`2017-09-25 11:58:35,`wxc971985892358997,`1800004561,`1900016021,`4200000012201709254136555152,`AQCAkL-XW69fTTcKDNP0Z7dYl29t,`,`JSAPI,`SUCCESS,`CFT,`CNY,`0.02,`0.00,`0,`0,`0.00,`0.00,`,`,`Guangdong Province Non-Tax WeChat Payment,`0.00000,`0.00%,`440000,`1713372148,`118610002,`1,`test_470690266
`2017-09-25 14:33:16,`wxc971985892358997,`1800004561,`1900016021,`4200000023201709254163519598,`AQCA9J_eW68VlT4KDNP0Z7c4qUGm,`,`JSAPI,`SUCCESS,`CFT,`CNY,`0.02,`0.00,`0,`0,`0.00,`0.00,`,`,`Guangdong Province Non-Tax WeChat Payment,`0.00000,`0.00%,`440000,`1713372154,`118610002,`1,`test_470690267
Total Transaction Count, Total Transaction Amount, Total Refund Amount, Total Enterprise Red Packet Refund Amount, Total Fee Amount
`6,`0.12,`0.00,`0.00,`0.00000
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or not the most recently obtained access_token. Please confirm the validity of the access_token."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "Certified Only",
    "Official Account": "Certified Only",
    "Service Account": "Certified Only"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
