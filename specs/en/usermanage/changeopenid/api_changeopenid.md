# Convert OpenID

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: changeopenid

This API is used for converting OpenIDs after the migration of Official Accounts and Service Accounts.

##### Application Scenarios

After an Official Account or Service Account is migrated, the OpenIDs of followers will change. Different Official Accounts or Service Accounts have different OpenIDs for the same WeChat user. After a successful migration, the OpenIDs of followers will be based on those of the target account (i.e., the new account). If the original account is not under an individual entity, you can use this API to convert OpenIDs.

##### API Purpose
After account migration, you can use this API to:

1. Convert the OpenIDs of followers of the original account to the OpenIDs of the new account.
2. Convert the OpenIDs of authorized users to the OpenIDs of the new account.
3. Convert the OpenIDs of users associated with card coupons to the OpenIDs of the new account.

##### Definitions

- Original account: The account intended for migration. It will be recycled once the review is completed and confirmed by the administrator.
- New account: The account designated to receive the followers. The new account remains fully functional throughout the entire process.

##### Notes

1. This API is not supported if the original account is under an individual entity.
2. Ensure that you obtain the user list of the original account before it is frozen, preferably before submitting the migration review. The conversion tool cannot be used without the user list of the original account. If the original account has already been recycled, you will no longer be able to call the API to retrieve the user list.
3. The API for converting OpenIDs is as follows. You can start calling this API after the account migration review is completed. The API is available for up to 15 days. If the account migration is not completed, the API call will return no result or an error. After 15 days from the account migration, this conversion API will expire and data can no longer be retrieved.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/changeopenid?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms to call using [component_access_token](/doc/oplatform/developers/dev/ComponentAccessToken.en.md), and also supports calling on behalf of Merchant call.

- After the service provider obtains any permission set authorization, it can use [authorizer_access_token](/doc/oplatform/developers/dev/AuthorizerAccessToken.en.md) to call on behalf of Merchant, for details please refer to [Third-party Call](/doc/oplatform/Third-party_Platforms/2.0/Before_Develop/call_interface.en.md) documentation.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Example": "ACCESS_TOKEN",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md)"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "from_appid",
    "Type": "string",
    "Required": "Yes",
    "Example": "gh_91ae50dfeb1c",
    "Description": "The original ID (original_id) of the original account, not the appid."
  },
  {
    "Parameter": "openid_list",
    "Type": "array",
    "Required": "Yes",
    "Example": "",
    "Description": "The user list of the original account retrieved in Step 1. These users must currently follow the old account, otherwise an error will occur. A maximum of 100 users per request."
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
    "Description": "Error description"
  },
  {
    "Parameter": "result_list",
    "Type": "objarray",
    "Description": "List of OpenID results"
  }
]
```

">

### Res.result_list(Array) `Object Payload`

List of OpenID results

```json
[
  {
    "Parameter": "ori_openid",
    "Type": "string",
    "Example": "oEmYbwN-n24jxvk4Sox81qedINkQ",
    "Description": "Old OpenID"
  },
  {
    "Parameter": "new_openid",
    "Type": "string",
    "Example": "o2FwqwI9xCsVadFah_HtpPfaR-X4",
    "Description": "New OpenID"
  },
  {
    "Parameter": "err_msg",
    "Type": "string",
    "Example": "ok",
    "Description": "Error description. \"ori_openid error\" indicates that this OpenID currently does not follow the old account."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

```json
{
    "from_appid": "gh_91ae50dfeb1c",
    "openid_list": "[\"oEmYbwN-n24jxvk4Sox81qedINkQ\",\"oEmYbwH9uVd4RKJk7ZZg6S zL6tTo\"]"
}
```

Response Example

```json
{
    "errcode": 0,
    "errmsg": "",
    "result_list": [
        {
            "ori_openid": "oEmYbwN-n24jxvk4Sox81qedINkQ",
            "new_openid": "o2FwqwI9xCsVadFah_HtpPfaR-X4",
            "err_msg": "ok"
        }
    ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "63178",
    "Error Description": "appid wrong",
    "Solution": "Incorrect from_appid parameter. There is no migration relationship between this parameter and the calling account."
  },
  {
    "Error Code": "63182",
    "Error Description": "openid_list empty",
    "Solution": "OpenID is empty."
  },
  {
    "Error Code": "63183",
    "Error Description": "appid error",
    "Solution": "No migration relationship exists for the appid."
  }
]
```

## 7. Applicable Scope

This API is used for converting OpenIDs after the migration of Official Accounts and Service Accounts. You can start calling this API after the account migration review is completed. The API is available for up to 15 days. If the account migration is not completed, the API call will return no result or an error. After 15 days from the account migration, this conversion API will expire and data can no longer be retrieved.
