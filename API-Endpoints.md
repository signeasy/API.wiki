**User Management**

- [GET /user](#get_user)
- [PUT /user](#put_user)
- [POST /user](#post_user)
- [POST /users](#post_users)
- [GET /user/settings](#get_settings)
- [GET /user/inappmsg/ios](#get_user_inappmsg_ios)
- [GET /user/inappmsg/android](#get_user_inappmsg_android)
- [GET /user/inappmsg/webapp](#get_user_inappmsg_webapp)
- [GET /user/referral](#get_user_referral)
- [PUT /user/settings](#put_settings)
- [POST /user/check](#check_user)
- [POST /user/logs](#post_user_logs)
- [POST /user/verify](#post_user_verify)
- [GET /user/status](#get_user_status)

**Fetching files**

- [GET /files](#get_files)
- [GET /files/original](#get_originals)
- [GET /files/original/<:id>](#get_original)
- [GET /files/signed](#get_signeds)
- [GET /files/signed/<:id>](#get_signed)
- [GET /files/draft](#get_drafts)
- [GET /files/draft/<:id>](#get_draft)
- [GET /files/pending](#get_pendings)
- [GET /files/pending/<:id>](#get_pending)

**Downloading files**

- [GET /files/original/<:id>/download/](#download_file)
- [GET /files/signed/<:id>/download/](#download_file)
- [GET /files/draft/<:id>/download/](#download_file)
- [GET /files/pending/<:id>/download/](#download_file)

**Creating files**

- [POST /files/original/](#post_original)
- [POST /files/draft/](#post_draft)
- [POST /files/signed/](#post_signed)
- [POST /files/signed/<:id>/reimport](#reimport_file)
- [POST /files/original/google](#post_original_google)

**Updating files**

- [PUT /files/original/<:id>](#put_original)
- [PUT /files/signed/<:id>](#put_signed)
- [PUT /files/draft/<:id>](#put_draft)

**Deleting files**

- [DELETE /files](#consolidated_delete) 
- [DELETE /files/original/<:id>](#delete_file) 
- [DELETE /files/signed/<:id>](#delete_file) 
- [DELETE /files/draft/<:id>](#delete_file)
- [DELETE /files/original/](#multi_delete_file) 
- [DELETE /files/signed/](#multi_delete_file) 
- [DELETE /files/draft/](#multi_delete_file)
- [POST /files/delete](#post_consolidated_delete)
- [POST /files/original/delete](#post_delete_file)
- [POST /files/signed/delete](#post_delete_file)
- [POST /files/draft/delete](#post_delete_file)

**Converting files**

- [POST /files/convert](#convert_file)

**Sharing files**

- [POST /files/share/](#share_file)

**Pending file Actions**
- [GET /files/pending/status](#get_pending_status)
- [POST /files/pending](#post_pending)
- [POST /files/pending/<:id>/decline](#pending_decline)
- [POST /files/pending/<:id>/cancel](#pending_cancel)
- [POST /files/pending/<:id>/remind](#pending_remind)
- [POST /files/pending/<:id>/finalize/annotation](#pending_annotate)
- [POST /files/pending/<:id>/finalize](#pending_finalize)
- [POST /files/pending/markers](#post_pending_markers)

---
### API return codes

- 200 : On successful request
- 201 : On successful update
- 401 : On invalid credentials, no response body.
- 500 : In case of any unhandled exception in the server
```json
{ "message": "Internal Server Error" }
```
---

---
### <a name="get_user"></a> GET /user

Retrieve information about a user.

**Requires** - 

Authorization header.

`GET /user` 

*Success* - 

```json
{
    "account_type": 0,
    "activation_time": 1395392655,
    "is_auto_renew": 0,
    "company": "signeasy",
    "company_size": null,
    "created_time": 1391545509,
    "document_credits": 0,
    "email": "pg@getsigneasy.com",
    "first_name": "asdfasdf",
    "id": 699829,
    "is_paid": 0,
    "last_name": null,
    "last_modified_time": 1395367450,
    "referrer_code": "gSwRXxut",
    "referrer_promo_left": 5,
    "subscription_expiry_time": null,
    "imported_file_count": 72,
    "signed_file_count": 16,
    "card_last4": null,
    "card_brand": null,
    "status": 1,
    "email_verified": 1
}
```

#### v3 comparison

Replaces - 
- get_acct_status.php
- validate_user_details.php

Changes - 

1. `is_subscription_expired` and `subscription_expired_in_days` is not present in the response as they can be derieved by the client itself. 
2. `doc_credits` is renamed to `document_credits`
3. `subsciption_expire_date` is renamed to `subscription_expiry_time`
4. More key name changes coming up. 
5. All time stamps are in GMT and indicate seconds since epoch

---
###  <a name="post_user"></a> POST /user

Create a new user. Note that this API sends out a welcome email. 

**Requires**

form fields - 
- email (str): Email of the user
- password_hash (str): sha256 hash of the base64 encoded password
- platform (str): Client OS - android, ios, blackberry or webapp
- login_source (str): Values of either 'facebook', 'google', 'email'. 
- version (str): The client app version

**Optional**
- first_name (str)
- last_name (str)
- company (str)
- company_size (int)
- is_email_verified (bool): If a email verification link has to be sent to the user. 
- coupon_code (str): If the coupon code is invalid, the API does not return any error message and continues with the user creation. 
- is_guest (bool): If guest access, set this optional parameter. Note that this has no effect on the verified status of the user. Use the `is_email_verified` parameter to send a verification email to the user. 
- device_id (str): Unique identifier for the device. 
- referral_code (str): If the referral code is invalid, the API does not return any error message and continues with the user creation. 

`POST /user`

*Success* - 

```json
{
    "id": 12334,
    "access_token": "eyJhbGciOiJIUzI1NiIsImV4caWF0IjoxNDEwMjY4NTQ5fQ"
}
```

**Failures** - Status code will be 200 in these cases. 

- Provided email is already being used by someone else as their alternate email
```json
{
    "error_code": "alternate_email_exists",
    "message": "Alternate email is already used"
}
```

- There is already an account with the provided email
```json
{
    "error_code": "account_exists",
    "message": "Account already exists"
}
```


---
###  <a name="post_users"></a> POST /users

This API will takes a list of user tuples in bulk and will return list of `user_id` mapped to those `user_email_id` 
internally this method wiill either create guest users for them, or use the existing accounts for the respective email addresses.
 
This method will work for a all valid set of data.

*Note: A rate limiter will be put on this method hence use with caution.*

A this point of time authorization header is not necessarily used internally for this API, but do send the authorization header, so that we can block calls from shady sources when needed.


Payload format:

```json
{
  "users": [
    {
      "email": "anand@getsigneasy.com",
      "first_name": "anand",
      "last_name": ""
    },
    {
      "email": "anand+stripe@getsigneasy.com",
      "first_name": "anand",
      "last_name": "stripe"
    }
  ],
  "platform": "webapp"
}
```

Response format:

```
[
  {
    "color_code": [
      255,
      165,
      0,
      0.35
    ],
    "email": "anand@getsigneasy.com",
    "first_name": "anand",
    "last_name": "",
    "user_id": 703364
  },
  {
    "color_code": [
      56,
      185,
      174,
      0.35
    ],
    "email": "anand+stripe@getsigneasy.com",
    "first_name": "user",
    "last_name": "2a",
    "user_id": 704333
  }
]
```

- color_code is a tuple in [R, G, B, A] format.

*Mind if redundant email_address are used only first record will be used and a single email address will be returned with a user_id.* 


#### v3 comparison

Replaces - 
- register_user.php

Changes - 

1. `mail_id` is renamed to `email`
2. `client_os` is renamed to `platform`
3. `fb_register` is renamed to `login_source`
4. `user_name` is split between `first_name` and `last_name`
5. `verify_email` is renamed to `is_email_verified`

---
### <a name="put_user"></a> PUT /user
Used to change a user's email. 
 
**Requires** 
Authorization header.

**Optional**
form fields - 

- email (str) - The new email you want to change to. 
- version (str) - The app version the user is using
- platform (str) - Client OS - android, ios, blackberry or webapp
- password_hash (str) - New password hash you want to change to.
- is_auto_renew (str) - Set the is_auto_renew flag for the user. Use this if the user cancels his subscription

`PUT /user/`

*Success* - 

204 will be the status code. 
No response body. 
An email will be sent to the new email address for verification, after which the user can use the new email. 

**Failures** - Status code will be 200 in these cases. 

- Provided email is already being used by someone else as their alternate email
```json
{
    "error_code": "alternate_email_exists",
    "message": "Alternate email is already used"
}
```

- There is already an account with the provided email
```json
{
    "error_code": "account_exists",
    "message": "Account already exists"
}
```

---
### <a name="get_settings"></a> GET /user/settings

Get the settings of the user.

**Requires** -

Authorization header.

`GET /user/settings`

*Success* - 

```json
{
    "settings_xml_string": "<?xml version=\\\"1.0\\\" encoding=\\\"UTF-8\\\"?>\\n<settings><premium><email_footer>0</email_footer><cc_email_address></cc_email_address></premium><default_settings><signature_color>Red</signature_color><date_format>Full: Day, Month, Date, Year</date_format><hello_text></hello_text><font_size>17</font_size><font_style>Italic</font_style><font_color>Red</font_color></default_settings><personal><name></name><initial>vvv                         b</initial><email></email><company></company><company_size></company_size></personal><custom_settings></custom_settings></settings>\\n"
}
```
#### v3 comparison

Replaces - 
- sync_user_settings.php

---

### <a name="get_user_inappmsg_ios"></a>GET /user/inappmsg/ios

Retrieve information about in-app message for iOS platform. Each in_app message can either have a URL or payload for linking to internal screens.


**Requires** -

Authorization header.

- form fields

**Optional, but recommended**

- locale(str) - Defaults to `en-us` when no value is given.
- message_id(int) - message id parsed from the response


`GET /user/inappmsg/ios`

*Success* -

```json

{
    "enable": true, 
    "icon-category": "info", 
    "inapp-category": "marketing", 
    "inapp-subcategory": "", 
    "message_id": 1, 
    "message_string": "Test Promo", 
    "payload": {
        "category": "marketing", 
        "extra_detail": "pro", 
        "screen": "purchase_plans", 
        "subcategory": "ios9_push"
    }, 
    "url": "www.getsigneasy.com"
}

```

---

### <a name="get_user_inappmsg_android"></a>GET /user/inappmsg/android

Retrieve information about in-app message for android platform. Each in_app message can either have a URL or payload for linking to internal screens.


**Requires** -

Authorization header.

- form fields

**Optional, but recommended**

- locale(str) - Defaults to `en-us` when no value is given.
- message_id(int) - message id parsed from the response


`GET /user/inappmsg/android`

*Success* -

```json

{
    "enable": true, 
    "icon-category": "info", 
    "inapp-category": "marketing", 
    "inapp-subcategory": "", 
    "message_id": 1, 
    "message_string": "Test Promo", 
    "payload": {
        "category": "marketing", 
        "extra_detail": "pro", 
        "screen": "purchase_plans", 
        "subcategory": "android_push"
    }, 
    "url": "www.getsigneasy.com"
}

```

---

### <a name="get_user_inappmsg_webapp"></a>GET /user/inappmsg/webapp

Retrieve information about in-app message for web application platform. Each in_app message can either have a URL or payload for linking to internal screens.


**Requires** -

Authorization header.

- form fields

**Optional, but recommended**

- locale(str) - Defaults to `en-us` when no value is given.
- message_id(int) - message id parsed from the response


`GET /user/inappmsg/webapp`

*Success* -

```json

{
    "enable": true, 
    "icon-category": "info", 
    "inapp-category": "marketing", 
    "inapp-subcategory": "", 
    "message_id": 2, 
    "message_string": "Test Promo", 
    "payload": {
        "category": "marketing", 
        "extra_detail": "pro", 
        "screen": "purchase_plans", 
        "subcategory": "webapp_push"
    }, 
    "url": "www.getsigneasy.com"
}

```

---


### <a name="get_user_referral"></a> GET /user/referral

Retrieve information about user's referral information such as current active promotion count (for referrer), total referral count, 
referral code of the user, and user's previous account details(true account details) if the `is_referral_promotion_active` flag is 
set to true otherwise the previous account details are set to `null`.

**Requires** - 

Authorization header.

`GET /user/referral` 

*Success* - 

```json
{
  "is_referral_promotion_active": true
  "active_referral_count": 4,
  "previous_account_details": {
    "account_type": null,
    "credits": null,
    "expiration_date": null,
    "is_paid": null
  },
  "referral_code": "2vb5f796",
  "total_referral_count": 26
}

```

---


### <a name="put_settings"></a>PUT /user/settings

Update the settings of the user. Note that this API sends out a verification email for alternate email. 

**Requires** -

Authorization header.

form fields - 
- settings_xml_string : Will update this field to whatever string is passed.

An example XML value would be
```xml
<?xml version="1.0" encoding="UTF-8"?>
    <settings>
        <premium>
            <email_footer>0</email_footer>
            <cc_email_address></cc_email_address>
        </premium>
        <default_settings>
            <signature_color>Red</signature_color>
            <date_format>Full: Day, Month, Date, Year</date_format>
            <hello_text>Hi there</hello_text>
            <font_size>17</font_size>
            <font_style>Italic</font_style>
            <font_color>Red</font_color>
        </default_settings>
        <personal>
        <name>Isham X</name>
        <initial></initial>
        <email></email>
        <company>SignEasy</company>
        <company_size>999</company_size>
    </personal>
    <custom_settings></custom_settings>
</settings>
```

`PUT /user/settings`

*Success* - 

Same as GET /user/<:id>/settings

**Failures** - Status code will be 200 in these cases. 

- Alternate email is already used as primary
```json
{
    "error_code": "account_exists",
    "message": "Alternate email is already used as primary"
}
```

- Alternate email is already being used by someone else
```json
{
    "error_code": "alternate_email_exists",
    "message": "Alternate email is already used"
}
```

- If the user account type is not defined in the db. This is very unlikely to happen
```json
{
    "error_code": "invalid_account_type",
    "message": "Contact SignEasy Support"
}
```


#### v3 comparison

Replaces - 
- sync_user_settings.php

---
### <a name="check_user"></a>POST /user/check

Check the status of an email. 

**Requires** -

Secret Authorization header. (Check the authentication section)

form fields - 

- email (str) - The new email you want to check the status of. 


`POST /user/check`

*Success* - 

1. If user account exists
```json
{
    "email": "user_account_exists"
}
```

2. If alternate email exists
```json
{
    "email": "alternate_email_exists"
}
```

3. If email does not exist as primary or alternate email
```json
{
    "email": "no_account_exists"
}
```
---
### <a name="post_user_logs"></a>POST /user/logs

Create a new log file for the user. This is for the mobile apps to dump user activity logs for further debugging.

**Requires** -

Authorization header

form fields - 

- platform (str) - android, ios, webapp 
- file (file) - the log file to be uploaded. It should be in the .log format


`POST /user/logs`

*Success* - Empty response and status code of 201

*Failure* - status code of 500

---
### <a name="post_user_verify"></a>POST /user/verify

Expires previous user activation links and sends a new activation link. Call this API when resend activation/verification link is to be sent. 

**Requires** 

form fields - 
- hash (str): The hash in the link sent in the email 

`POST /user/verify`

*Success* -  No response body, status code of 204.

**Failures**

- If an invalid/wrong hash is supplied in the request

```json
{
    "error_code": "invalid_credentials",
    "message": "Invalid credentials"
}
```
---
### <a name="get_user_status"></a>GET /user/status

Returns the status of the account.

**Requires**

Authorization header.

`GET /user/status`

*Success* -

```json
{
  "email_verified": 1,
  "id": 700656,
  "status": 1
}

```


| **Field**      | **Description**                                       |
|----------------|-------------------------------------------------------|
| email_verified | int: 0: email is not verified, 1: email is verified   |
| id             | int:,user_id of the authorized and authenticated user |
| status         | int: 0: account is inactive, 1: account is active     |


**Failures**

- If an invalid/wrong hash is supplied in the request

```json
{
    "error_code": "invalid_credentials",
    "message": "Invalid credentials"
}
```

---
### <a name="get_files"></a>GET /files

Retreives all the files of a user.

**Requires** -

Authorization header.

`GET /files`

*Success* - 

```json
{
    "count": 5,
    "draft": {
        "count": 2,
        "files": [
            {
                "created_time": 1408950164,
                "file_size": 148838,
                "id": 1171,
                "last_modified_time": 1408950164,
                "name": "H000180CM010780_.pdf"
            },
            {
                "created_time": 1408951783,
                "file_size": 502169,
                "id": 1177,
                "last_modified_time": 1408951783,
                "name": "Try it now - demo.pdf"
            }
        ]
    },
    "original": {
        "count": 2,
        "files": [
            {
                "created_time": 1408948557,
                "id": 3114300,
                "last_modified_time": 1408948477,
                "name": "H000180CM010780_.pdf"
            },
            {
                "created_time": 1408947448,
                "id": 3114298,
                "last_modified_time": 1408947448,
                "name": "Try it now - demo.pdf"
            }
        ]
    },
    "signed": {
        "count": 1,
        "files": [
            {
                "created_time": 1409296771,
                "checksum": "bc3dc717816e9ef027600c57b8373d5fc50fe72d2b746d9",
                "id": 1085102,
                "last_modified_time": 1409296771,
                "name": "H000180CM010780_.pdf",
                "public_identifier": "9Bu9ULkQboiY2uB9Ff7Iig=="
            }
        ]
    }
    "pending": {
        "count": 1,
        "files": [
            {
                "created_time": 1439375702,
                "id": 46,
                "is_ordered": 1,
                "last_modified_time": 1439375711,
                "name": "a new file.pdf",
                "next": null,
                "owner_email": "pg@getsigneasy.com",
                "owner_first_name": "",
                "owner_last_name": "",
                "owner_company": "",
                "recipients": [
                    {
                        "created_time": 1439375703,
                        "email": "pg+testing@getsigneasy.com",
                        "first_name": "P",
                        "last_name": "G",
                        "last_modified_time": 1439375703,
                        "order_id": 1,
                        "recipient_id": 65,
                        "status": "not_viewed"
                    },
                    {
                        "created_time": 1439375703,
                        "email": "pg+test@getsigneasy.com",
                        "first_name": null,
                        "last_name": null,
                        "last_modified_time": 1439375703,
                        "order_id": 2,
                        "recipient_id": 64,
                        "status": "not_viewed"
                    }
                ],
                "status": "canceled"
            }
        ]
    }
}
```

#### v3 comparison

Replaces - 
- get_file_list.php

Changes - 

1. `created_time_unix_format` is renamed to `created_time` and the timestamp is in GMT
2. `modified_time_unix_format` is renamed to `modified_time` and the timestamp is in GMT
3. Older `created_time` and `modified_time` are now removed.
4. `audittrail` & `fingerprint` is replaced as `checksum`



---
### <a name="get_docs_all"></a>GET /docs/all

Retreives all the docs of a user (docs are pending, signed and drafts).

**Requires** -

Authorization header.

`GET /docs/all`

*Success* - 

```json
{
    "count": 5,
    "draft": {
        "count": 2,
        "files": [
            {
                "created_time": 1408950164,
                "file_size": 148838,
                "id": 1171,
                "last_modified_time": 1408950164,
                "name": "H000180CM010780_.pdf"
            },
            {
                "created_time": 1408951783,
                "file_size": 502169,
                "id": 1177,
                "last_modified_time": 1408951783,
                "name": "Try it now - demo.pdf"
            }
        ]
    },
    "signed": {
        "count": 1,
        "files": [
            {
                "created_time": 1409296771,
                "checksum": "bc3dc717816e9ef027600c57b8373d5fc50fe72d2b746d9",
                "id": 1085102,
                "last_modified_time": 1409296771,
                "name": "H000180CM010780_.pdf",
                "public_identifier": "9Bu9ULkQboiY2uB9Ff7Iig=="
            }
        ]
    }
    "pending": {
        "count": 1,
        "files": [
            {
                "created_time": 1439375702,
                "id": 46,
                "is_ordered": 1,
                "last_modified_time": 1439375711,
                "name": "a new file.pdf",
                "next": null,
                "owner_email": "pg@getsigneasy.com",
                "owner_first_name": "",
                "owner_last_name": "",
                "owner_company": "",
                "recipients": [
                    {
                        "created_time": 1439375703,
                        "email": "pg+testing@getsigneasy.com",
                        "first_name": "P",
                        "last_name": "G",
                        "last_modified_time": 1439375703,
                        "order_id": 1,
                        "recipient_id": 65,
                        "status": "not_viewed"
                    },
                    {
                        "created_time": 1439375703,
                        "email": "pg+test@getsigneasy.com",
                        "first_name": null,
                        "last_name": null,
                        "last_modified_time": 1439375703,
                        "order_id": 2,
                        "recipient_id": 64,
                        "status": "not_viewed"
                    }
                ],
                "status": "canceled"
            }
        ]
    },
    "status":"ok"
}
```


for successful response json will contain a field called `status` will be `ok` otherwise `error`.

---
### <a name="get_originals"></a>GET /files/original

Retrieve information about all the original file of a user.

**Requires** 

Authorization Header. 

`GET /files/original/`

*Success* -

```json
{
    "count": 3,
    "files": [
        {
            "created_time": 1408948557,
            "id": 3114300,
            "last_modified_time": 1408948477,
            "name": "H000180CM010780_.pdf"
        },
        {
            "created_time": 1408949190,
            "id": 3114302,
            "last_modified_time": 1408949111,
            "name": "intl_nuñez.pdf"
        },
        {
            "created_time": 1408947448,
            "id": 3114298,
            "last_modified_time": 1408947448,
            "name": "Try it now - demo.pdf"
        }
    ]
}
```



---
### <a name="get_original"></a>GET /files/original/<:int:original_file_id>

Retrieve information about a original file of a user with id `original_file_id`

**Requires** 

Authorization Header. 

`GET /files/original/3114302`

*Success* -

```json
{
    "created_time": 1408949190,
    "id": 3114302,
    "last_modified_time": 1408949111,
    "name": "intl_nuñez.pdf"
}
```


---
### <a name="get_signeds"></a>GET /files/signed

Retrieve information about all the signed files of a user. 

**Requires** 

Authorization Header. 

`GET /files/signed/`

*Success* -

```json
{
    "count": 2,
    "files": [
        {
            "created_time": 1409296771,
            "checksum": "bc3dc717816e9ef027600c57b8373bf6943e3407320b1bd5fc50fe72d2b746d9",
            "id": 1085102,
            "last_modified_time": 1409296771,
            "name": "H000180CM010780_.pdf",
            "pending_file": null,
            "public_identifier": "9Bu9ULkQboiY2uB9Ff7Iig=="
        },
        {
            "created_time": 1409223471,
            "checksum": "bc600c57b8373bf6943e3403dc71781d5fc50fe72d6e9ef0277320b1b2b746d9",
            "id": 1028510,
            "last_modified_time": 1409219677,
            "name": "Hello, How are you?.pdf",
            "pending_file":  {
                "created_time": 1441613193,
                "id": 283,
                "is_ordered": 1,
                "last_modified_time": 1441613208,
                "name": "冲盖机停开机调整要.pdf",
                "next": null,
                "owner_email": "pg@getsigneasy.com",
                "owner_first_name": "",
                "owner_last_name": "",
                "owner_company": "",
                "recipients": [
                    {
                        "created_time": 1441613193,
                        "email": "pg@getsigneasy.com",
                        "first_name": "",
                        "last_name": "",
                        "last_modified_time": 1441613208,
                        "order_id": 1,
                        "recipient_id": 522,
                        "status": "finalized"
                    }
                ],
                "status": "complete"
            },
            "public_identifier": "E740MX4j3vFOobTo7iWLZQ==" 
        }
   ]
}
```
---
### <a name="get_signed"></a>GET /files/signed/<:int:signed_file_id>

Retrieve information about a original file of a user with id `signed_file_id`

**Requires** 

Authorization Header. 

`GET /files/signed/1085102`

*Success* -

```json
{
    "created_time": 1409296771,
    "checksum": "bc3dc717816e9ef027600c57b8370b1bd5fc50fe72d2b746d9",
    "id": 1085102,
    "last_modified_time": 1409296771,
    "name": "H000180CM010780_.pdf",
	"pending_file":  {
		"created_time": 1441613193,
		"id": 283,
		"is_ordered": 1,
		"last_modified_time": 1441613208,
		"name": "冲盖机停开机调整要.pdf",
		"next": null,
		"owner_email": "pg@getsigneasy.com",
		"owner_first_name": "",
		"owner_last_name": "",
		"owner_company": "",
		"recipients": [
			{
				"created_time": 1441613193,
				"email": "pg@getsigneasy.com",
				"first_name": "",
				"last_name": "",
				"last_modified_time": 1441613208,
				"order_id": 1,
				"recipient_id": 522,
				"status": "finalized"
			}
		],
		"status": "complete"
	},
	"public_identifier": "E740MX4j3vFOobTo7iWLZQ=="
}
```

---
### <a name="get_drafts"></a>GET /files/draft

Retrieve information about all the draft files of a user. 

**Requires** 

Authorization Header. 

`GET /files/draft/`

*Success* -

```json
{
    "count": 2,
    "files": [
        {
            "created_time": 1408950195,
            "file_size": 149176,
            "id": 1172,
            "last_modified_time": 1408951729,
            "name": "H00018.pdf"
        },
        {
            "created_time": 1408951192,
            "file_size": 148840,
            "id": 1175,
            "last_modified_time": 1408951192,
            "name": "H000180C.pdf"
        }
    ]
}
```
---
### <a name="get_draft"></a>GET /files/draft/<:int:draft_file_id>

Retrieve information about a draft file of a user with id `draft_file_id`

**Requires** 

Authorization Header. 

`GET files/draft/1172`

*Success* -

```json
{
    "created_time": 1408950195,
    "file_size": 149176,
    "id": 1172,
    "last_modified_time": 1408951729,
    "name": "H00018.pdf"
}
```
---
### <a name="get_pendings"></a>GET /files/pending

Retrieve information about all the pending files of a user, including all the pending files where s/he is the owner and recipient
This API returns a response irrespective of whether the pending file is complete, incomplete, canceled or recipient_declined. 

**Requires** 

Authorization Header. 

`GET /files/pending/`

*Success* -

```json
{
    "count": 2,
    "files": [
        {
            "created_time": 1439460652,
            "id": 68,
            "is_ordered": 1, # if the signature request recipients have to sign in order or not
            "last_modified_time": 1439460652,
            "logo": null, # Use for enterprise accounts
            "name": "Testing.pdf",
            "next": 108, # The next recipient ID who is to sign/take action on the document
            "owner_email": "pg+2@getsigneasy.com",
            "owner_first_name": "PG",
            "owner_last_name": "2",
			"owner_company": "",
            "recipients": [
                {
                    "created_time": 1439460652,
                    "email": "pg@getsigneasy.com",
                    "first_name": "",
                    "last_name": "",
                    "last_modified_time": 1439460652,
                    "order_id": 1, # Order number of this recipient
                    "recipient_id": 108,
                    "status": "not_viewed"
                },
                {
                    "created_time": 1439460652,
                    "email": "pg+3@getsigneasy.com",
                    "first_name": "P",
                    "last_name": "G",
                    "last_modified_time": 1439460652,
                    "order_id": 2,
                    "recipient_id": 109,
                    "status": "not_viewed"
                }
            ],
            "status": "incomplete"
        },
        {
            "created_time": 1439460908,
            "id": 69,
            "is_ordered": 1,
            "last_modified_time": 1439460908,
            "logo": null,
            "name": "a new file.pdf",
            "next": 110,
            "owner_email": "pg@getsigneasy.com",
            "owner_first_name": "",
            "owner_last_name": "",
			"owner_company": "",
			"has_markers": 1,
            "recipients": [
                {
                    "created_time": 1439460908,
                    "email": "pg@getsigneasy.com",
                    "first_name": "",
                    "last_name": "",
                    "last_modified_time": 1439460908,
                    "order_id": 1,
                    "recipient_id": 110,
                    "status": "not_viewed"
                },
                {
                    "created_time": 1439460908,
                    "email": "pg+2@getsigneasy.com",
                    "first_name": "PG",
                    "last_name": "2",
                    "last_modified_time": 1439460908,
                    "order_id": 2,
                    "recipient_id": 111,
                    "status": "not_viewed"
                }
            ],
            "status": "incomplete"
        }
    ]
}
```
---
### <a name="get_pending"></a>GET /files/pending/<:int:pending_file_id>

Retrieve information about a pending file of a user with id `pending_file_id`

**Requires** 

Authorization Header. 

`GET /files/pending/69`

*Success* -

```json
{
    "created_time": 1439460908,
    "id": 69,
    "is_ordered": 1,
    "last_modified_time": 1439460908,
	"logo": "https://s3.amazonaws.com/selogos/700888/logo.png",
    "name": "a new file.pdf",
    "next": 110,
    "owner_email": "pg@getsigneasy.com",
    "owner_first_name": "",
    "owner_last_name": "",
	"owner_company": "",
	"has_markers": 1,
    "recipients": [
        {
            "created_time": 1439460908,
            "email": "pg@getsigneasy.com",
            "first_name": "",
            "last_name": "",
            "last_modified_time": 1439460908,
            "order_id": 1,
            "recipient_id": 110,
            "status": "not_viewed"
        },
        {
            "created_time": 1439460908,
            "email": "pg+2@getsigneasy.com",
            "first_name": "PG",
            "last_name": "2",
            "last_modified_time": 1439460908,
            "order_id": 2,
            "recipient_id": 111,
            "status": "not_viewed"
        }
    ],
    "status": "incomplete"
}
```


---
### <a name="download_file"></a>GET /files/(original/signed/draft/pending)/<:id>/download/

Download the actual file contents of file with `id`

**Requires** 

Authorization Header or hashed authentication.

**Optional**
form fields - 

- attachment (bool) - If the download should be as an attachment. If true, then the Content-Disposition would be `attachment` and filename would be present in the headers for the browser to pick up.

`GET files/draft/1172/download/`

*Success* -
Stream of file content

Headers - 
```
Cache-Control →public, max-age=43200
Connection →keep-alive
Content-Encoding →gzip
Content-Type →application/pdf
Date →Thu, 09 Oct 2014 07:15:36 GMT
Expires →Thu, 09 Oct 2014 19:15:36 GMT
Last-Modified →Mon, 25 Aug 2014 13:12:42 GMT
Server →nginx/1.4.6 (Ubuntu)
Transfer-Encoding →chunked
```

Make sure you handle the compressed file body (gzip). You can request a decompressed file by setting `Accept-Encoding` header to `deflate`. 

In case of pending file an extra Header param is available, which contains the unix timestamp of when that file was last changed can be used for detecting stale file in RS flow.

```
X-last-modified-time: 1474871421
```

**Failures** 

1. When the file is not present in the server storage. Status code will be 200

```json
{
    "error_code": "file_not_found",
    "message": "File not found"
}
```


#### v3 comparison

Replaces - 
- get_user_file.php

Changes - 

1. gzip is the default compression of files
2. The transfer of the file is chunked, so you won't find the length of the response in the headers. Chunked transfer enables the client to start processing the data as soon as it arrives
3. Content-Type would be `application/pdf` instead of `application/octet-stream`
4. These headers are not sent anymore - `Content-Description`, `Content-Disposition`, `X-SE-file-id`, `X-SE-filename-display`, `X-SE-created-time`, `X-SE-modified-time`, `X-SE-checksum`, `Content-Length`

---

### <a name="put_original"></a>PUT /files/original/<:id>

Update a original file. Use this API to either rename an original file or update the contents of an original file. 
 
**Requires** 
- Authorization Header

**Optional**

form fields - 

- name (str) - New name of the file (make sure you include extension of the file)
- file (actual file) - Actual file to be uploaded


`PUT /files/original/631`

with form fields - 

1. name -> "Testing only Name change.pdf"

*Success* - 204, no response body

Status code - 204, 

**Failures** - Status code will be 200 in these cases. 

- File name already exists
```json
{
    "error_code": "filename_exists",
    "message": "There is already a file with the same name. Please use a different name."
}
```

---
### <a name="put_signed"></a>PUT /files/signed/<:id>
Rename a file. 

Send in the new name as a form parameter. 
 
**Requires** 
- Authorization Header

form fields - 

- name (str) - New name of the file (make sure you include extension of the file)


`PUT /files/original/3114298`

*Success* - 

Status code - 204, no response body.

**Failures** - Status code will be 200 in these cases. 

- File name already exists
```json
{
    "error_code": "filename_exists",
    "message": "There is already a file with the same name. Please use a different name."
}
```

#### v3 comparison

Replaces - 
- rename_user_file.php

---

### <a name="put_draft"></a>PUT /files/draft/<:id>
Update a draft file. Use this API to either rename a draft file or update the contents of a draft file. 
 
**Requires** 
- Authorization Header

**Optional**

form fields - 

- name (str) - New name of the file (make sure you include extension of the file)
- file (actual file) - Actual file to be uploaded
- file_last_modified_time - The `modified_time` of the file after a GET /files/draft/<:id> is called
- size - File size


`PUT /files/draft/631`
with form fields - 

1. name -> "Testing only Name change.pdf"

*Success* - 

Status code - 200, 
```json
{
    "created_time": 1403594199,
    "file_size": 3412,
    "id": 631,
    "last_modified_time": 1413799907,
    "name": "Testing only Name change.pdf"
}
```

**Failures** - Status code will be 200 in these cases. 

- User is not allowed to upload draft
```json
{
    "error_code": "user_not_pro",
    "message": "Basic users are not allowed to sync drafts"
}
```

- Draft copy is stale. 
```json
{
    "error_code": "stale_copy",
    "message": "Draft outdated. Please update the file"
}
```

#### v3 comparison

Replaces - 
- upload_draft_file.php
- rename_user_file.php

Changes - 

1. Compression of the uploaded file is specified through request headers and not specific form fields
2. `file_name` is renamed to `name`
3. `file_size` is renamed to `size`
4. zip compression is discarded in favor of gzip
5. No need to manually send the extension. The file extension is extracted from the file name. 
6. No need to manually send both compressed file size and actual file size. The server automatically detects the compressed file size and returns appropriate response if decompression is unsuccessful. 

---

### <a name="consolidated_delete"></a>DELETE /files/
Delete multiple files of any type at once. 
Note that there is no option to delete a pending file. Only Cancel. 

**Requires** 
- Authorization Header

Form fields or Query string (Optional)
- signed (comma separated list): list of signed file ids to be deleted, separated by commas
- original (comma separated list): list of original file ids to be deleted, separated by commas
- draft (comma separated list): list of draft file ids to be deleted, separated by commas

`DELETE /files/`

with original as 1085509, 1085510, 1085511

signed as 10855, 10855, 10855

draft as 1009, 110, 1011

*Success* - 

Status code - 204, no response body.

**Failure scenarios** 

- If user doesn't have access to a particular file, a 401 is returned
- If a file with the id is not present, a 401 is returned as the API assumes the user is trying to delete a file that he doesn't have access to. 

In both the cases, the execution stops and even the valid files are not deleted. 

#### v3 comparison

Replaces - 
- delete_user_file.php

---


### <a name="delete_file"></a>DELETE /files/(original/signed/draft)/<:id>
Delete a file. 

**Requires** 
- Authorization Header


`DELETE /files/original/3114298`

*Success* - 

Status code - 204, no response body.

**Failure scenarios** 

- If user doesn't have access to a particular file, a 401 is returned
- If a file with the id is not present, a 401 is returned as the API assumes the user is trying to delete a file that he doesn't have access to. 


#### v3 comparison

Replaces - 
- delete_user_file.php

---

### <a name="multi_delete_file"></a>DELETE /files/(original/signed/draft)/
Delete multiple files at once. 

**Requires** 
- Authorization Header

Form fields or Query string
- id (comma separated list): list of ids to be deleted, separated by commas. 

`DELETE /files/original/`

with id as 234,253425,263634

*Success* - 

Status code - 204, no response body.

**Failure scenarios** 

- If user doesn't have access to a particular file, a 401 is returned
- If a file with the id is not present, a 401 is returned as the API assumes the user is trying to delete a file that he doesn't have access to. 

In both the cases, the execution stops and even the valid files are not deleted. 

#### v3 comparison

Replaces - 
- delete_user_file.php

---

### <a name="post_consolidated_delete"></a>POST /files/delete
Delete multiple files of any type at once. 

**Requires** 
- Authorization Header

Form fields or Query string (Optional)
- signed (comma separated list): list of signed file ids to be deleted, separated by commas
- original (comma separated list): list of original file ids to be deleted, separated by commas
- draft (comma separated list): list of draft file ids to be deleted, separated by commas

`POST /files/delete`

with original as 1085509, 1085510, 1085511

signed as 10855, 10855, 10855

draft as 1009, 110, 1011

*Success* - 

Status code - 204, no response body.

**Failure scenarios** 

- If user doesn't have access to a particular file, a 401 is returned
- If a file with the id is not present, a 401 is returned as the API assumes the user is trying to delete a file that he doesn't have access to. 

In both the cases, the execution stops and even the valid files are not deleted. 

#### v3 comparison

Replaces - 
- delete_user_file.php

---

### <a name="post_delete_file"></a>POST /files/(original/signed/draft)/delete
Delete multiple files at once. 

**Requires** 
- Authorization Header

Form fields or Query string
- id (comma separated list): list of ids to be deleted, separated by commas. 

`POST /files/original/delete`

with id as 234,253425,263634

*Success* - 

Status code - 204, no response body.

**Failure scenarios** 

- If user doesn't have access to a particular file, a 401 is returned
- If a file with the id is not present, a 401 is returned as the API assumes the user is trying to delete a file that he doesn't have access to. 

#### v3 comparison

Replaces - 
- delete_user_file.php

---

### <a name="post_original"></a>POST /files/original/

Create a new original file

**Requires**
- Authorization Header

Form fields
- name (str): Display name of the file (make sure you include extension of the file.)
- file (actual file): The actual file being imported

**Optional**

- size (int): Size of the file being uploaded
- rename_if_exists (bool): Append timestamp to filename if filename already exists. Defaults to false and returns `filename_exists` error in such a case. 

The file can be gzip compressed and uploaded to speed up the upload. Make sure you set the Content-Encoding header as 'gzip' for the server to recognize the compression. If you do not pass any Content-Encoding header, the server assumes a uncompressed file upload. 

`POST /files/original/`
with 
name - TDonate.pdf
size - 23434
file - actual_file

*Success* - 

```json
{
    "created_time": 1413798221,
    "id": 3092010,
    "last_modified_time": 1413798221,
    "name": "TDonate.pdf"
}

```

**Failures** - Status code will be 200 in these cases. 

- File name already exists
```json
{
    "error_code": "filename_exists",
    "message": "There is already a file with the same name. Please use a different name."
}
```
- File could not be converted
```json
{
    "error_code": "file_conversion_failure",
    "message": "File could not be converted to PDF."
}
```

#### v3 comparison

Replaces - 
- v3/import_file_in_app.php

Changes - 

1. `file_name` is renamed to `name`
2. `file_size` is renamed to `size`
3. zip compression is discarded in favor of gzip
4. No need to manually send the extension. The file extension is extracted from the file name. 
5. Compression of the uploaded file is specified through request headers and not specific form fields

---
### <a name="post_draft"></a>POST /files/draft/

Create a new draft file. Note that this API cannot be used to update an existing draft file. This is to only create a new draft file.

For ios version greater and equal to 5.7.3 and android version greater and equal to 4.2.0 and webapp version greater and equal to 2.2.5, draft sync is enabled for all types of users.

**Requires**
- Authorization Header

Form fields
- name (str): Display name of the file (make sure you include extension of the file.)
- size (int): Size of the file being uploaded
- file (actual file): The actual file being imported


**Optional, but recommended**
- version - The version of the app
- platform - ios, android, webapp

The file can be gzip compressed and uploaded to speed up the upload. Make sure you set the Content-Encoding header as 'gzip' for the server to recognize the compression. If you do not pass any Content-Encoding header, the server assumes a uncompressed file upload. 

`POST /files/draft/`
with 
name - PSC.pdf
size - 23423
file - actual_file

*Success* - 

```json
{
    "created_time": 1413798685,
    "file_size": 23423,
    "id": 644,
    "last_modified_time": 1413798685,
    "name": "PSC.pdf"
}

```

**Failures** - Status code will be 200 in these cases. 

- If user is not pro, draft sync is not allowed. 
```json
{
    "error_code": "user_not_pro",
    "message": "Basic users are not allowed to sync drafts"
}
```
- If a draft with the same name already exists
```json
{
    "error_code": "filename_exists",
    "message": "There is already a file with the same name. Please use a different name."
}
```

#### v3 comparison

Replaces - 
- v3/upload_draft_file.php

Changes - 

1. Updating an existing draft with a newer copy is not allowed in POST /files/draft/. This is because, POST calls are meant to create a new resource and not update and existing one. Use PUT /files/draft/<:draft_file_id> if you want to update an existing draft file. 
2. `file_name` is renamed to `name`
3. `file_size` is renamed to `size`
4. zip compression is discarded in favor of gzip
5. No need to manually send the extension. The file extension is extracted from the file name. 
6. No need to manually send both compressed file size and actual file size. The server automatically detects the compressed file size and returns appropriate response if decompression is unsuccessful. 
7. Compression of the uploaded file is specified through request headers and not specific form fields

---
### <a name="post_signed"></a>POST /files/signed/

Create a new signed file. 

**Requires**
- Authorization Header

Form fields
- name (str): Display name of the file (make sure you include extension of the file.)
- size (int): Size of the file being uploaded
- file (actual file): The actual file being imported
- platform (str): ios, android, webapp...
- source_file_type (str): draft, original, guest (Specifies that the file was finalized from draft state or original state or guest state)
- source_file_id (int): original_file_id or draft_file_id (Make sure that you are using the corresponding source_file_type). If the client hasn't stored the draft file id, use -1 as the id. The server will search for the corresponding source file and use it. This applies to only draft file type and not original file type. 
- parent_file_id (int): Not a required field. Use this to specify the original file id of a draft file which is being finalized. Note that, even if the parent_file_id is deleted it can be used here. 

The file can be gzip compressed and uploaded to speed up the upload. Make sure you set the Content-Encoding header as 'gzip' for the server to recognize the compression. If you do not pass any Content-Encoding header, the server assumes a uncompressed file upload. 

`POST /files/signed/`


- name - PSC.pdf
- size - 23423
- file - actual_file
- source_file_type - draft
- source_file_id - 644

*Success* - 

```json
{
    "checksum": "0ca48710f5006f96ee549954f1e80ac3c88585e294a53ce627173ba057960922",
    "created_time": 1413980922,
    "id": 1084642,
    "last_modified_time": 1413980922,
    "name": "PSC.pdf"
}
```

If you try to create another signed file with the same draft file 

`POST /files/signed/`

- name - PSC.pdf
- size - 23423
- file - actual_file
- source_file_type - draft
- source_file_id - 644

*Failure*

```json
{
    "error_code": "draft_deleted",
    "message": "Draft is deleted on another device, please refresh the file list"
}
```

If you try to create a signed file with a draft/original file that the logged in user does not have access to,

`POST /files/signed/`


- name - PSC.pdf
- size - 23423
- file - actual_file
- source_file_type - draft
- source_file_id - 666

*Failure*

```json
{
    "error_code": "draft_file_unauthorized",
    "message": "User does not have access to the draft file"
}
```

If you try to create a signed file with a parent file that the logged in user does not own. 

`POST /files/signed/`


- name - PSC.pdf
- size - 23423
- file - actual_file
- source_file_type - draft
- source_file_id - 666
- parent_file_id - 0000

*Failure*

```json
{
    "error_code": "parent_file_unauthorized",
    "message": "User does not have access to the parent file"
}
```

A successful finalization of a original file - 

`POST /files/signed/`


- name - sf3.pdf
- size - 233
- file - actual_file
- source_file_type - original
- source_file_id - 3091999

*Success* - 

```json
{
    "checksum": "ce51d7547801308ce71474e44a1a08dd10b26c854b5c17064c762a2a4c0e6f8c",
    "created_time": 1413981852,
    "id": 1084643,
    "last_modified_time": 1413981852,
    "name": "sf3.pdf"
}
```

**Other Failures** - Status code will be 200 in these cases. 

- If the user is basic and has run out of credits 
```json
{
    "error_code": "credit_limit_reached",
    "message": "User does not have enough credits to sign"
}
```
- If a signed file with the same name already exists
```json
{
    "error_code": "filename_exists",
    "message": "There is already a file with the same name. Please use a different name."
}
```


#### v3 comparison

Replaces - 
- v3/upload_locally_signed_file.php
- v3/attach_file.php

---
### <a name="post_original_google"></a>POST /files/original/google

Create a new original file from Google Drive. Note that the response of this API is different from POST /files/original.

**Requires**
- Authorization Header

Form fields
- authorization_code (str): Authorization code from the oAuth2 response from Google Drive
- file_id (str): The file id of the file to be imported


`POST /files/original/google`

*Success* - 

```json
{
    "created_time": 1413798221,
    "id": 3092010,
    "last_modified_time": 1413798221,
    "name": "TDonate.pdf",
    "size": 2343,
    "type": "gdocs"
}

```

**Failures** - Status code will be 200 in these cases. 

Apart from the failures cases from the usual file import API (POST /files/original), there is an additional case to be handled - 

- Authorization code supplied was either invalid or already redeemed 
```json
{
    "error_code": "invalid_authorization_code",
    "message": "The authorization code could not be verified from Google"
}
```
---

### <a name="share_file"></a>POST /files/share/

Share the file to the recipient via email with a message.

**Requires** 

Authorization Header. 

Form fields 
- recipients (str list): List of email ids.

**Optional**
- message (str): Email body.
- signed (id list) - List of signed file ids to be shared
- original (id list) - List of original file ids to be shared

Note that either of one of `signed` or `original` parameter has to be set, else there is no effect of using the API.

`POST files/share/`

with signed list as 234 (a valid signed file id)

*Success* -

200 will be the status code.

```json
{
    "errors": {
        "original": [],
        "signed": []
    }
}
```

**Failures**  

200 on File-not-found errors.

1. When the file is not present in the server storage or the user does not have access to that file, the file id will be added to error file id list.
Note that this API fails silently. If there are 3 files in the list and one is faulty, the other 2 will be sent and the 3rd one will be sent as part of the error response.

```json
{
    "errors": {
        "original": [23423, 234234, 223],
        "signed": [2343]
    }
}
```

400 on Invalid or empty recipient emails.

1. When the email recipients sent for sharing the files are not valid. The invalid recipients are added to the list. Note that no emails will be sent to any recipient when an invalid email is found.

```json
{
    "errors": {
        "invalid_emails" : ["example@@@com", "invalidemail.com"]
    }
}
```

2. When the recipients field is empty.

```json
{
    "errors": {
        "error_message" : "No recipients found"
    }
}
```

### <a name="reimport_file"></a>POST /files/signed/<:id>/reimport/

Reimport a signed file as a original file.  

**Requires**
- Authorization Header

Form fields
- name (str): Display name of the file (make sure you include extension of the file.)

`POST /files/signed/12324/reimport/`


- name - PSC.pdf

```json
{
    "created_time": 1413798221,
    "id": 3092010,
    "last_modified_time": 1413798221,
    "name": "TDonate.pdf"
}

```

**Failures** - Status code will be 200 in these cases. 

- If a signed file with the same name already exists
```json
{
    "error_code": "filename_exists",
    "message": "There is already a file with the same name. Please use a different name."
}
```

#### v3 comparison

Replaces - 
- v3/reimport_signed_file.php


Changes - 

1. `file_name` is renamed to `name`
2. no need to send `signed_file_id` as a form field as it is already part of the URL.

---
### <a name="convert_file"></a>POST /files/convert

Convert a non pdf file to pdf.

**Requires** -

Secret Authorization header. (Check the authentication section)

form fields - 

Form fields
- name (str): Display name of the file (make sure you include extension of the file.)
- size (int): Size of the file being uploaded
- file (actual file): The actual file being imported

The file can be gzip compressed and uploaded to speed up the upload. Make sure you set the Content-Encoding header as 'gzip' for the server to recognize the compression. If you do not pass any Content-Encoding header, the server assumes a uncompressed file upload. 

`POST /files/convert/`
with 
name - TDonate.docx
size - 23434
file - actual_file

*Success* - 

The file content will be streamed
```

**Failures** - Status code will be 200 in these cases. 

- File could not be converted
```json
{
    "error_code": "file_conversion_failure",
    "message": "File could not be converted to PDF."
}
```

---
### <a name="redeem_discount"></a>POST /redeem/discount/

Fetch the details of a discount code. 

**Requires**
- Authorization Header

Form fields or query string -

- code (str): Discount code
- account_type (int): The account the discount code applies to. 

`POST /redeem/discount/`

code : HAPPYSIGNING15
account_type : 1

```json
{
    "account_type": 3,
    "discount_percentage": 20
}

```

**Failures** - Status code will be 200 in these cases. 

- If the code doesn't exist, or the account_type is wrong.
```json
{
    "error_code": "invalid_code",
    "message": "Invalid discount code"
}
```

---

### <a name="redeem_code"></a>POST /redeem/coupon/

Apply the coupon code for the user. This is a generic API which handles both business codes and promo codes.

**Requires**
- Authorization Header

Form fields or query string -

- code (str): Promo code

`POST /redeem/coupon/`

code : DROPBOXPROMO

*Success* - 

Status code - 200

```json
{
    "account_type": 2,
	"subscription_expiry_time": 1454838322
}
```

**Failures** - Status code will be 200 in these cases. 

Refer failure cases [here](#redeem_promo) and [here](#redeem_business). 

#### v3 comparison

Replaces - 
- verify_promo_code.php

Changes - 

1. `promo_code` is changed to `code`

---

### <a name="redeem_promo"></a>POST /redeem/coupon/promo/

Apply the promo coupon code for the user. 

**Requires**
- Authorization Header

Form fields or query string -

- code (str): Promo code

`POST /redeem/coupon/promo`

code : DROPBOXPROMO

*Success* - 

Status code - 204, no response body.

**Failures** - Status code will be 200 in these cases. 

- If the code doesn't exist
```json
{
    "error_code": "invalid_code",
    "message": "Invalid coupon code"
}
```

- If the coupon has reached the maximum number of times it can be used
```json
{
    "error_code": "coupon_limit_reached",
    "message": "Coupon usage limit reached"
}
```

- If coupon expired
```json
{
    "error_code": "code_expired",
    "message": "Coupon code expired"
}
```

- If coupon does not apply to the user's email domain
```json
{
    "error_code": "invalid_domain",
    "message": "Coupon code not applicable to user email domain"
}
```

- If the coupon was already used by the user
```json
{
    "error_code": "coupon_code_used",
    "message": "Coupon code already used"
}
```


#### v3 comparison

Replaces - 
- verify_promo_code.php

Changes - 

1. `promo_code` is changed to `code`

---


### <a name="redeem_business"></a>POST /redeem/coupon/business/

Apply the business coupon code for the user. 

**Requires**
- Authorization Header

Form fields or query string -

- code (str): Promo code

`POST /redeem/coupon/business`

code : SEV_1234234

*Success* - 

Status code - 204, no response body.

**Failures** - Status code will be 200 in these cases. 

- If the code doesn't exist
```json
{
    "error_code": "invalid_code",
    "message": "Invalid business code"
}
```

- If coupon expired
```json
{
    "error_code": "code_expired",
    "message": "Coupon code expired"
}
```

- If the coupon is already used
```json
{
    "error_code": "coupon_code_used",
    "message": "Coupon code already used"
}
```

- If the coupon code has an invalid account_type in the backend. This is highly unlikely
```json
{
    "error_code": "invalid_account_type",
    "message": "Contact SignEasy support with coupon details"
}
```


#### v3 comparison

Replaces - 
- verify_promo_code.php

Changes -

1. `promo_code` is changed to `code`

---

### <a name="redeem_refer"></a>POST /redeem/refer/

Apply a referral code to a user. 

**Requires**
- Authorization Header

Form fields or query string -

- code (str): Promo code

`POST /redeem/refer`

code : dfg6wedf

*Success* - 

Status code - 204, no response body.

**Failures** - Status code will be 200 in these cases. 

- If the code doesn't exist
```json
{
    "error_code": "invalid_code",
    "message": "Invalid referral code"
}
```

- If the referral code has reached its limit of usages
```json
{
    "error_code": "coupon_limit_reached",
    "message": "Referral code usage limit reached"
}
```

- If a user tries to use a referral code after already using one before. 
```json
{
    "error_code": "code_used",
    "message": "You cannot use referral system more than once"
}
```


#### v3 comparison

Replaces - 
- v3/apply_email_referral_code.php

Changes -

1. `referal_code` is changed to `code`

---

### <a name="purchase_android"></a>POST /purchase/android/

Verify an In App Purchase made in an Android device. Note that this API sends out a purchase confirmation email.
Note: Sandbox purchases is turned on only for `builds@getsigneasy.com`, `apoorva@getsigneasy.com`, `j@j.co`, `siddharth@getsigneasy.com`, `pg@getsigneasy.com`, `santhosh@getsigneasy.com`, `vijay@getsigneasy.com`, `abhay@getsigneasy.com`

**Requires**
- Authorization Header

Form fields -

- receipt_data (str): Required field. The JSON that is returned by Google upon a successful purchase. Send this as a string form field
- amount (int): Amount that the user paid in USD cents
- iap_id (str): The iap id (eg. com.glykka.easysign.docs.10) that the user just bought. Optional
- currency_code (str): Use `INR` or `inr` to specify the reduced prices for India. Else, this will be ignored.


`POST /purchase/android`

receipt_data - `{"orderId":"12992349763169054705758.1393430778697112","packageName":"com.glykka.easysign","productId":"com.glykka.easysign.docs.10","purchaseTime":1416817748971,"purchaseState":0,"purchaseToken":"cbkebcoemincjcfaemnlphhh.AO-J1OyoEvjZAFmrcal-d7d8fdfTt6__F_llZbwp2y3QWnPNnt0wu6UAsp_4ze63OIUv2jO_OOZ3QfabA1SiGGVQfbZdZRjZwda4Lp44nZqbMsX0DKicUIDyrtPUGb0HymiwtGvHIbAt2mMGL6OtXRZp1-YqyaStXQ"}`

iap_id - `com.glykka.easysign.docs.10`

amount - 500

*Success* - 

Status code - 204, no response body.

**Failures** - Status code will be 200 in these cases. 

- If the receipt_data is invalid 
```json
{
    "error_code": "invalid_receipt",
    "message": "The purchase could not be verified from Google"
}
```

- If the receipt was already processed
```json
{
    "error_code": "duplicate_token_id",
    "message": "This purchase has already been processed"
}
```

- If the receipt is older than 30 days or if the expiry of the subscription is in the past
```json
{
    "error_code": "old_token_id",
    "message": "This purchase is too old to process"
}
```

- If the user account could not be updated, possibly due to a MySQL issue.
```json
{
    "error_code": "purchase_failed",
    "message": "Possible internal server error, please try again"
}
```


#### v3 comparison

Replaces - 
- v3/verify_product_gp.php

Changes -

1. `iap_id` is now needed to be sent by the client
2. `receiptdata` is changed to `receipt_data`

---

### <a name="purchase_ios"></a>POST /purchase/ios/

Verify an In App Purchase made in an iOS device. Note that this API sends out a purchase confirmation email.

**Requires**
- Authorization Header

Form fields -

- receipt_data (str): The receipt that is returned by Apple upon a successful purchase. Send this as a string form field
- iap_id (str): The iap id (eg. com.glykka.easysign.docs.10) that the user just bought

**Optional**- 
- sandbox (bool): Set this to true or 1 if its a sandbox purchase. It defaults to False.
- amount (int): Amount that the user paid in int 
- currency_code (str): Use the 3 digit currency code 

`POST /purchase/ios`

receipt_data - `MIIT5wYJKoZIhvcNAQcCoIIT2DCCE9QCAQExCzAJBgUrDgMCGgUAMIIDmAYJKoZIhvcNAQcBoIIDiQSCA4UxggOBMAoCARQCAQEEAgwAMAsCAQ4CAQEEAwIBWTALAgEZAgEBBAMCAQMwDAIBCgIBAQQEFgI0KzANAgELAgEBBAU......./of8pq8DWfMziUO6rj7L1k4RXQ3qjemX8ha4MrwArVh8Xv+6dd0Vc0kKkVn9GAII4UZUVVsGJROSljxldp8/7th+eU0+oA0GyY5LOkZ7QVlpzU4JdC4j9FdtbPHyzBQZa3vaRaGuFM9O/JjrAoxCQQ=`

iap_id - `com.glykka.easysign.docs.10`

*Success* - 

Status code - 204, no response body.

**Failures** - Status code will be 200 in these cases. 

- If the receipt_data is invalid 
```json
{
    "error_code": "invalid_receipt",
    "message": "The verification from Apple failed"
}
```

- If a wrong iap_id was submitted, there could be errors in parsing the response from Apple
```json
{
    "error_code": "invalid_receipt",
    "message": "Either invalid receipt or invalid iap id"
}
```

- If the receipt was already processed
```json
{
    "error_code": "duplicate_token_id",
    "message": "This purchase has already been processed"
}
```

- If the receipt is older than 30 days
```json
{
    "error_code": "old_token_id",
    "message": "This purchase is too old to process"
}
```

- If the user account could not be updated, possibly due to a MySQL issue.
```json
{
    "error_code": "purchase_failed",
    "message": "Possible internal server error, please try again"
}
```

#### v3 comparison

Replaces - 
- v3/verify_product_gp.php

Changes -

1. `iap_id` is now needed to be sent by the client
2. `receiptdata` is changed to `receipt_data`

---

### <a name="purchase_web_team"></a>POST /purchase/webapp/team/

Make a new webapp team purchase. This does not apply to consumer transactions. 

**Requires**
- Authorization Header

Form fields -

- stripe_token (str): The unique token generated using stripe.js using the publishable keys. 
- amount (int): The final purchase amount the user will be paying. This value will be in cents.
- currency_code (str): usd only for now. 
- iap_id (str): The iap id (eg. com.glykka.easysign.docs.10) that the user just bought
- quantity (int): The number of licenses being bought.

**Optional**- 
- discount_code (str): If a discount code was applied. 
- team_name (str): Name for the team, if any.

Stripe publishable keys - 

DEV - `pk_gntwHvLHofAttORkhrgZVC0iJ0IdB`
PROD - `pk_nfs3Kg0LGFEhlnMVe2pRzeo2l4fsU` 

`POST /purchase/webapp`

stripe_token - 'tok_5dLFwkC8XkuqBX'

iap_id - `com.glykka.easysign.pro.oneyear`

amount - 40000

currency_code - usd

quantity - 10


*Success* - 

Status code - 204, no response body.

**Failures** - Status code will be 200 in these cases. 

- If the stripe_token is invalid 
```json
{
    "error_code": "invalid_token",
    "message": "Invalid stripe token"
}
```

- If the receipt was already processed
```json
{
    "error_code": "duplicate_token_id",
    "message": "This purchase has already been processed"
}
```

- If the supplied credit card details was invalid (this will be part of the stripe token)
```json
{
    "error_code": "invalid_card",
    "message": "The card could not be charged"
}
```

- If there was a problem communication with the Stripe API. 
```json
{
    "error_code": "stripe_error",
    "message": "Something went wrong with Stripe API"
}
```

- If an invalid amount was supplied 
```json
{
	"error_code": "invalid_amount",
	"message": "Invalid amount supplied"
}
```

---

### <a name="purchase_web_subscription"></a>POST /purchase/webapp/subscription/

Make a new webapp subscription purchase. This is a auto renew purchase.

**Requires**
- Authorization Header

Form fields -

- stripe_token (str): The unique token generated using stripe.js using the publishable keys. 
- iap_id (str): The iap id (eg. com.glykka.easysign.pro.oneyear) that the user just bought
- currency_code (str): usd only for now. 

**Optional**- 
- discount_code (str): If a discount code was applied. 

Stripe publishable keys - 

DEV - `pk_gntwHvLHofAttORkhrgZVC0iJ0IdB`

PROD - `pk_nfs3Kg0LGFEhlnMVe2pRzeo2l4fsU` 

`POST /purchase/webapp/subscription`

stripe_token - 'tok_5dLFwkC8XkuqBX'
iap_id - `com.glykka.easysign.pro.oneyear`
currency_code - usd

*Success* - 

Status code - 204, no response body.

**Failures** - Status code will be 200 in these cases. 

- If the stripe_token is invalid 
```json
{
    "error_code": "invalid_token",
    "message": "Invalid stripe token"
}
```

- If the user account could not be updated, possibly due to a MySQL issue.
```json
{
    "error_code": "purchase_failed",
    "message": "Possible internal server error, please try again"
}
```

- If the supplied credit card details was invalid (this will be part of the stripe token)
```json
{
    "error_code": "invalid_card",
    "message": "The card could not be charged"
}
```

- If there was a problem communication with the Stripe API. 
```json
{
    "error_code": "stripe_error",
    "message": "Something went wrong with Stripe API"
}
```

- If the customer has already subscribed to the plan
```json
{
	"error_code": "invalid_plan",
	"message": "User is already subscribed to this plan"
}

```

---

### <a name="cancel_web_subscription"></a>POST /purchase/webapp/subscription/cancel/

Cancel a subscription. Note that this API will only cancel the auto renew of the subscription and not the subscription itself.

**Requires**
- Authorization Header

`POST /purchase/webapp/subscription/cancel`

*Success* - 

Status code - 204, no response body.

**Failures** - Status code will be 200 in these cases. 

- If there was a problem communication with the Stripe API. 
```json
{
    "error_code": "stripe_error",
    "message": "Something went wrong with Stripe API"
}
```

- If the customer has not subscription to be canceled 
```json
{
	"error_code": "invalid_plan",
	"message": "User is not subscribed to any plan"
}

```
---

### <a name="get_webapp_purchases"></a> GET /purchase/webapp

Retrieve information about a user's purchases on webapp. Note that this API returns only purchases and not promotions or admin changes.

**Requires** - 

Authorization header.

Params - 

- limit (int) - Number of purchases in each page
- offset (int) - The offset of the purchases. It starts from 0.

If you want 10 purchases starting from the beginning, use limit = 10 and offset = 0. 
If you want the next 5 purchases, use limit = 5 and offset = 10.

`GET /purchase/`

*Success* - 

Status code is 200. 

```json
{
    "count": 59,
    "purchases": [
        {
            "created_time": 1448881549,
            "iap_id": "com.glykka.easysign.premium.oneyear",
            "num_licenses": 10,
            "order_id": "WB_1448881549431",
            "platform": "webapp",
            "purchase_amount": 40000,
            "team_name": "",
            "type": "volume_purchase"
        },
        {
            "created_time": 1448880503,
            "iap_id": "com.glykka.easysign.premium.oneyear",
            "num_licenses": 1,
            "order_id": "WB_1448880502909",
            "platform": "webapp",
            "purchase_amount": 4000,
            "team_name": "",
            "type": "volume_purchase"
        },
        {
            "created_time": 1426245144,
            "iap_id": "com.glykka.easysign.business.oneyear",
            "num_licenses": 0,
            "order_id": "WC_1426245144935",
            "platform": "webapp",
            "purchase_amount": 8000,
            "team_name": "",
            "type": "web_consumer"
        }
    ]
}
```
---

### <a name="get_ios_purchases"></a> GET /purchase/ios

Retrieve information about a user's purchases on iOS. Note that this API returns only purchases and not promotions or admin changes.

**Requires** - 

Authorization header.

Params - 

- limit (int) - Number of purchases in each page
- offset (int) - The offset of the purchases. It starts from 0.

If you want 10 purchases starting from the beginning, use limit = 10 and offset = 0. 
If you want the next 5 purchases, use limit = 5 and offset = 10.

`GET /purchase/ios/`

*Success* - 

Status code is 200. 

```json
{
    "count": 22,
    "purchases": [
        {
            "created_time": 1449570817,
            "iap_id": "com.glykka.easysign.pro.oneyear",
            "order_id": null,
            "platform": "ios",
            "type": "purchase"
        },
        {
            "created_time": 1449567592,
            "iap_id": "com.glykka.easysign.pro.oneyear",
            "order_id": null,
            "platform": "ios",
            "type": "purchase"
        },
        {
            "created_time": 1449141828,
            "iap_id": "com.glykka.easysign.docs.10",
            "order_id": null,
            "platform": "ios",
            "type": "purchase"
        }
    ]
}
```
---

### <a name="last_android_purchase"></a> GET /purchase/android/last

Retrieve information about a user's last android purchase. 
`type` can be - purchase, promo, marketing, etc. 
`platform` - android
`id` here is the transaction id. Not be confused with the user id.

**Requires** - 

Authorization header.

`GET /purchase/android/last` 

*Success* - 

```json
{
    "created_time": 1417578614,
    "iap_id": "com.glykka.easysign.docs.10",
    "id": 763875,
    "last_modified_time": 1417578614,
    "platform": "android",
    "transaction_receipt": null,
    "type": "purchase"
}
```

---
### <a name="last_ios_purchase"></a> GET /purchase/ios/last

Retrieve information about a user's last ios purchase. 
`type` can be - purchase, promo, marketing, etc. 
`platform` - ios
`id` here is the transaction id. Not be confused with the user id.

**Requires** - 

Authorization header.

`GET /purchase/ios/last` 

*Success* - 

```json
{
    "created_time": 1417578514,
    "iap_id": "com.glykka.easysign.docs.10",
    "id": 763775,
    "last_modified_time": 1417538614,
    "platform": "ios",
    "transaction_receipt": null,
    "type": "purchase"
}
```
---
### <a name="all_transactions"></a> GET /purchase/

Retrieve all the transactions of a user, including admin, promo, referral and purchase.

`type` can be - purchase, promo, marketing, etc. Make sure your code can handle any string here
`platform` - android | ios | webapp | blackberry etc. 
`id` here is the transaction id. Not be confused with the user id.

**Requires** - 

Authorization header.

Params - 

- limit (int) - Number of purchases in each page
- offset (int) - The offset of the purchases. It starts from 0.

If you want 10 purchases starting from the beginning, use limit = 10 and offset = 0. 
If you want the next 5 purchases, use limit = 5 and offset = 10.

`GET /purchase/` 

*Success* - 

```json
{
    "count": 2,
    "purchases": [
        {
            "created_time": 1465387121,
            "iap_id": "com.glykka.easysign.business.oneyear",
            "order_id": null,
            "platform": "webapp",
            "type": "coupon_volume"
        },
        {
            "created_time": 1464874838,
            "iap_id": "com.glykka.easysign.pro.oneyear",
            "order_id": "",
            "platform": "ios",
            "type": "purchase"
        }
    ]
}

```


---
### <a name="update_stripe_card"></a> POST /purchase/webapp/card

Update the Card details for a customer in STRIPE.

**Requires** -

Authorization header.

`POST /purchase/webapp/card`

Form fields -

stripe_token (str): The unique token generated using stripe.js using the publishable keys.

*Success* - 

Status code - 204, no response body.

**Failures** - Status code will be 200 in these cases. 

- If there was a problem communication with the Stripe API. 
```json
{
    "error_code": "stripe_error",
    "message": "Something went wrong with Stripe API"
}
```

---
### <a name="draft_annotation_update"></a> POST /files/draft/annotation

Create a new draft file with annotations. Pass the right version and platform to stay up to date with draft sync policy changes.

**Requires** - 

Authorization header.

JSON - (Only JSON is supported in this API.)

- payload - string encoded XFDF
- password - If the document is password protected
- flatten - If the document should be flattened after annotating
- source_file_id - The source file id of the draft 
- name - The name of the draft file 

**Optional**
- version - The version of the app
- platform - ios, android, webapp


`POST /files/draft/annotation`

*Success* - 201, with the same response and error messages as `POST /files/draft`


**Failures** - Status code will be 200 in these cases. 

Along with the other cases as that of `POST /files/signed`

- If the file could not be annotated
```json
{
    "error_code": "annotation_failure",
    "message": "File could not be annotated"
}
```
---

### <a name="draft_annotate"></a> PUT /files/draft/<int:draft_file_id>/annotation

Update a draft file with new annotations.

**Requires** - 

Authorization header.

JSON - (Only JSON is supported in this API.)

- payload - string encoded XFDF
- password - If the document is password protected
- flatten - If the document should be flattened after annotating
- file_last_modified_time - The existing last_modified_time for the draft


`PUT /files/draft/234/annotation`

*Success* - 200, with the same response and error messages as `POST /files/draft`


**Failures** - Status code will be 200 in these cases. 

Along with the other cases as that of `POST /files/signed`

- If the file could not be annotated
```json
{
    "error_code": "annotation_failure",
    "message": "File could not be annotated"
}
```

---
### <a name="signed_annotate"></a> POST /files/signed/annotation

Create a new signed file along with annotations.

**Requires** - 

Authorization header.


JSON - (Only JSON is supported in this API.)

- payload - string encoded XFDF
- password - If the document is password protected
- flatten - If the document should be flattened after annotating
- name (str): Display name of the file (make sure you include extension of the file.)
- platform (str): ios, android, webapp...
- source_file_type (str): draft, original (Specifies that the file was finalized from draft state or original state)
- source_file_id (int): original_file_id or draft_file_id (Make sure that you are using the corresponding source_file_type). If the client hasn't stored the draft file id, use -1 as the id. The server will search for the corresponding source file and use it. This applies to only draft file type and not original file type. 
- parent_file_id (int): Not a required field. Use this to specify the original file id of a draft file which is being finalized. Note that, even if the parent_file_id is deleted it can be used here. 


`POST /files/signed/annotation`

*Success* - 201, with the same response and error messages as `POST /files/signed`

**Failures** - Status code will be 200 in these cases. 

Along with the other cases as that of `POST /files/signed`

- If the file could not be annotated
```json
{
    "error_code": "annotation_failure",
    "message": "File could not be annotated"
}
```
---
### <a name="pending_annotate"></a> POST /files/pending/<:id>/finalize/annotation

Finalize a pending file by one of the recipients.

**Requires** - 

Authorization header.

JSON - (Only JSON is supported in this API.)

- payload - string encoded XFDF
- password - If the document is password protected
- platform (str): ios, android, webapp...
- has_markers (int): optional set it to 1 if file has markers
- last_modified_time(long int): timestamp of when the copy of the file was grabbed.
- rotation (hashmap): holds the page number as key and rotation angle as the value.
- fields (hashmap): holds the field identifier (metadata since its unique) mapped to another hashmap having properties mapped to value; currently API just supports `font-size`.

`POST /files/pending/<:id>/finalize/annotation`

*Sample Request*

```json
{
    "payload": "<?xml version=\"1.0\" encoding=\"UTF-8\" ?><xfdf xmlns=\"http://ns.adobe.com/xfdf/\" xml:space=\"preserve\"><pdf-info xmlns=\"http://www.pdftron.com/pdfinfo\" version=\"2\"><ffield type=\"Tx\" name=\"eyJzZV9zaWduZXJfbmFtZSI6IiIsInNlX3NpZ25lcl9pZCI6NzAzMzY0LCJzZV90eXBlIjoidGV4dCIsInNlX2FkZGl0aW9uYWxfaW5mbyI6Ik1NL0REL1lZIiwic2VfcmVxdWlyZWQiOnRydWUsInNlX2Fubm90X2NvbG9yIjoicmdiYSgyNTUsMjU1LDI1NSwxKSIsInNlX3NpZ25lcl9jb2xvciI6InJnYmEoMjU1LDE2NSwwLDAuMzUpIiwic2VfbWFya2VyX2lkIjowfQ==\" flags=\"Multiline\"><font name=\"Roboto-Regular\" size=\"12\" /></ffield><widget field=\"eyJzZV9zaWduZXJfbmFtZSI6IiIsInNlX3NpZ25lcl9pZCI6NzAzMzY0LCJzZV90eXBlIjoidGV4dCIsInNlX2FkZGl0aW9uYWxfaW5mbyI6Ik1NL0REL1lZIiwic2VfcmVxdWlyZWQiOnRydWUsInNlX2Fubm90X2NvbG9yIjoicmdiYSgyNTUsMjU1LDI1NSwxKSIsInNlX3NpZ25lcl9jb2xvciI6InJnYmEoMjU1LDE2NSwwLDAuMzUpIiwic2VfbWFya2VyX2lkIjowfQ==\" flags=\"NoPrint\" page=\"1\"><rect x1=\"223.313\" x2=\"392.16\" y1=\"686.471\" y2=\"737.533\" /></widget></pdf-info><fields><field name=\"eyJzZV9zaWduZXJfbmFtZSI6IiIsInNlX3NpZ25lcl9pZCI6NzAzMzY0LCJzZV90eXBlIjoidGV4dCIsInNlX2FkZGl0aW9uYWxfaW5mbyI6Ik1NL0REL1lZIiwic2VfcmVxdWlyZWQiOnRydWUsInNlX2Fubm90X2NvbG9yIjoicmdiYSgyNTUsMjU1LDI1NSwxKSIsInNlX3NpZ25lcl9jb2xvciI6InJnYmEoMjU1LDE2NSwwLDAuMzUpIiwic2VfbWFya2VyX2lkIjowfQ==\"><value>Anand was here !</value></field></fields><annots /><pages><defmtx matrix=\"1.3333333333333333,0,0,-1.3333333333333333,0,1056\" /></pages></xfdf>",
    "password": "",
    "platform": "webapp",
    "last_modified_time": 1492160554,
    "rotation": {},
    "fields": {
        "eyJzZV9zaWduZXJfbmFtZSI6IiIsInNlX3NpZ25lcl9pZCI6NzAzMzY0LCJzZV90eXBlIjoidGV4dCIsInNlX2FkZGl0aW9uYWxfaW5mbyI6Ik1NL0REL1lZIiwic2VfcmVxdWlyZWQiOnRydWUsInNlX2Fubm90X2NvbG9yIjoicmdiYSgyNTUsMjU1LDI1NSwxKSIsInNlX3NpZ25lcl9jb2xvciI6InJnYmEoMjU1LDE2NSwwLDAuMzUpIiwic2VfbWFya2VyX2lkIjowfQ==": {
            "font-size": 16
        }
    }
}
```

*Success* - 201 and empty body.

**Failures** - Status code will be 200 in these cases. 

- If the file could not be annotated
```json
{
    "error_code": "annotation_failure",
    "message": "File could not be annotated"
}
```

- If older/stale file (try downloading the file again and put annotations and post back) server will respon with the following body:
```json
{
    "msg": "file in inconsistent state, try downloading again",
    "error_code”:”stale_file"
}
```
---

### <a name="pending_finalize"></a> POST /files/pending/<:id>/finalize

Finalize a pending file by one of the recipients. This API is to be used by the mobile clients which handle flattening on their own. 

**Requires** - 

Authorization header.

- file: The flattened file
- platform (str): ios, android, webapp...
- last_modified_time(long int): timestamp of when the copy of the file was grabbed. (Optional for sequential RS)

`POST /files/pending/<:id>/finalize`

*Success* - 201 and empty body.

**Failures** - Status code will be 200 in these cases. 

- If older/stale file (try downloading the file again and put annotations and post back) server will respon with the following body:
```json
{
    "msg": "file in inconsistent state, try downloading again",
    "error_code”:”stale_file"
}
```

---
### <a name="post_pending_markers"></a> POST /files/pending/markers

Creating an RS with a marker, most of the payload and response remains same as `POST /files/pending` only a new field called `xfdf_str` has been added.

*Note: all the recipients must be pre registered using `POST /users/` call, they cannot be created here unlike `POST /files/pending` as 400 will be send in that case.*

Expected payload format:

```json
{
    "recipients": [
        {
            "email": "anand+ipush2@getsigneasy.com",
            "first_name": "Anand",
            "last_name": "ipush2"
        }
    ],
    "original_file_id": 3134842,
    "is_ordered": 0,
    "message": "ta ta ta ta",
    "xfdf_str": "<?xml version=\"1.0\" encoding=\"UTF-8\"?>\n        <xfdf xmlns=\"http://ns.adobe.com/xfdf/\" xml:space=\"preserve\">\n          <pdf-info xmlns=\"http://www.pdftron.com/pdfinfo\" version=\"2\"/>\n          <fields/>\n          <annots>\n            <square subject=\"{&quot;se_signer_name&quot;:&quot;Santhosh&quot;,&quot;se_signer_id&quot;:&quot;abc@gmail.com&quot;,&quot;se_type&quot;:&quot;signature&quot;,&quot;se_additional_info&quot;:&quot;mm/dd/yyyy&quot;,&quot;se_required&quot;:true,&quot;se_annot_color&quot;:&quot;#FFFFFF&quot;,&quot;se_signer_color&quot;:&quot;rgba(250, 133, 96, 0.35)&quot;}\" page=\"0\" rect=\"292.583199,622.90635,436.583199,649.15635\" flags=\"print\" name=\"84f59766-bacb-4e75-f8b2-ed2090aeb2db\" title=\"Guest\" date=\"D:20161123192520+05'30'\" color=\"#01FFFF\" width=\"0.75\" opacity=\"1\" fringe=\"0,0,0,0\" creationdate=\"D:20161123192520+05'30'\"/>\n          </annots>\n          <pages>\n            <defmtx matrix=\"1.3333333333333333,0,0,-1.3333333333333333,0,1056\"/>\n          </pages>\n        </xfdf>"
}
```


Successful response will be:

```json
{
  "pending_file_id": 3270
}
```


as of now all error codes and responses are same as `POST /files/pending` unless mentioned specifically.

---

### <a name="post_signature_link"></a> POST /signature/link

Send an email link for the user to draw his signature on a mobile device.

**Requires** - 

Authorization header.

- email: The email address to which the signature link is to be sent.

`POST /signature/link` 

*Success* - No response body, status code of 204.

---

### <a name="get_signature_link"></a> GET /signature/link

Check whether the hash_value sent along with email link generated for the user to sign on a mobile device has expired or not.

**Requires** - 

Params - 

- hash: The hash that you want to check for expiry

`GET /signature/link/` 

*Success* - json, 200 as status code, when the hash generated is not expired `is_expired` is `false`, when expired it is `true` 

```
{
	"is_expired": true
}
```

---
### <a name="post_signature"></a> POST /signature/

Create a signature for the user. You can use either hash auth or basic auth for this call.  

**Requires** - 

Authorization header or access_hash

Params - 

- signature - The signature to be stored. The server won't perform any modifications to this signature.  
- type - `signature` or `initials`


`POST /signature/` 

*Success* - No response body, status code of 201.

*Failures* - 

- If the hash is invalid or expired 

---
### <a name="get_signature"></a> GET /signature/

Fetch the signature if available. 

**Requires** - 

Authorization header.

`GET /signature/` 

*Success* - json, 200 as status code

```
{
	"signature": ["data:image/svg+xml;base64,PD94bWwgdmVyc2l................vbj0iMS4wIiBlb"],
	"initials": ["data:image/svg+xml;base64,PD94bWwgdmVyc2l................vbj0iMS4wIiBlb"]
}
```

---
### <a name="post_drawing"></a> POST /drawing/

Create a drawing for the user, which can either be a `signature` or `initials`. Supports only basee64 encoded PNG drawings.

**Requires** - 

Authorization header or access_hash

Params - 

- signature - Base64 encodded signature. The server will save the signature as a file and won't perform any modifications. Please use png signatures only.
Eg. `data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAZgAAACXCAYAAAAoGk00AAAAAXNSR0IArs4c6QAAABxpRE9UAAAAAgAAAAAAAABMAAAAKAAAAEwAAABLAAASMLr7Y4QAABH.....`

- type - `signature` or `initials`

`POST /drawing/` 

*Success* - status code of 201

```json
{
	"last_modified_time": 1234235345
}

```

*Failures* - 

- If an invalid signature format is used. Eg, svg instead of png. 

```json
{
    "error_code": "invalid_signature_format",
	"message": "Invalid Signature format. Use only PNG base64 encoded signatures"
}
```



---
### <a name="get_drawing"></a> GET /drawing/

Fetch drawings, if available.

**Requires** - 

Authorization header.

`GET /drawing/` 

*Success* - json, 200 as status code

```
{
    "initials": [
        {
            "data": "data:image/png;base64,phalgsdfaunsignature",
            "is_deleted": 0,
            "last_modified_time": 1438143786
        }
    ],
    "signature": [
        {
            "data": "data:image/png;base64,phalgsdfaunsignature",
            "last_modified_time": 1438143783,
            "is_deleted": 0
        }
    ]
}
```

If a signature is deleted, it will have the deleted flag set to 1 and data to empty. But it is advisable to rely on the `is_deleted` key rather than `data`. 
```
{
    "initials": [
        {
            "data": "",
            "is_deleted": 1,
            "last_modified_time": 1438143786
        }
    ],
    "signature": [
        {
            "data": "data:image/png;base64,phalgsdfaunsignature",
            "last_modified_time": 1438143783,
            "is_deleted": 0
        }
    ]
}
```


---
### <a name="delete_drawing"></a>DELETE /drawing/
Delete a drawing.

**Requires** 
- Authorization Header

Form fields or Query string (Optional)
- type - `signature` or `initials`

`DELETE /drawing/`

*Success* - 

Status code - 204, no response body.

---
### <a name="post_drawing_delete"></a>POST /drawing/delete/
Delete a drawing.

**Requires** 
- Authorization Header

Form fields or Query string (Optional)
- type - `signature` or `initials`

`POST /drawing/delete/`

*Success* - 

Status code - 204, no response body.

---
### <a name="post_hash"></a> POST /hash/

Create a one time access hash to be used with APIs that allow hashed authentication. 

**Requires** - 

Authorization header.

Params - 

- type (str) - Use `access_hash` to generate a one time access hash.  

`POST /hash/` 

*Success* - status code of 200 

```
{
    "access_hash": "3da0836d3b32402b8df64d8b5f373ceb96a406163f6b4e0ca475b3a1c08c4541"
}
```
---
### <a name="get_pending_status"></a> GET /pending/status

Get the status of a pending file using a request hash. This API can be used when a user clicks on the invite to sign link in his email.
This API returns a response irrespective of whether the pending file is complete, incomplete, canceled or declined. 

**Requires** - 
Params - 

- request_hash (str) - The request hash sent in the email 

`GET /files/pending/status?request_hash=samplerequesthashthisisnotwhatitwilllooklike`

*Success* - json, 200 as status code

```
{
    "access_token": "access hash will be sent only if the recipient is guest. Else it would be null",
    "created_time": 1439545723,
    "hash_recipient_id": 133,
    "id": 80,
    "is_guest": false,
    "is_ordered": 0,
    "last_modified_time": 1439545723,
    "name": "a new file.pdf",
    "next": null,
    "owner_email": "pg@getsigneasy.com",
    "owner_first_name": "",
    "owner_last_name": "",
	"owner_company": "",
	"has_markers": 0/1,
    "recipients": [
        {
            "created_time": 1439545723,
            "email": "pg+2@getsigneasy.com",
            "first_name": "PG",
            "last_name": "2",
            "last_modified_time": 1439545723,
            "order_id": 1,
            "recipient_id": 132,
            "recipient_user_id": 11223,
            "status": "not_viewed" | "viewed" | "finalized" | "declined"
        },
        {
            "created_time": 1439545723,
            "email": "pg@getsigneasy.com",
            "first_name": "",
            "last_name": "",
            "last_modified_time": 1439545723,
            "order_id": 2,
            "recipient_id": 133,
            "recipient_user_id": 2233,
            "status": "not_viewed" | "viewed" | "finalized" | "declined"
        }
    ],
    "status": "incomplete" | "complete" | "canceled" | "recipient_declined"
}
```
*Failures* - 

- If an invalid request hash is used - status code of 401. 

```json
{
    "error_code": "invalid_credentials",
	"message": "Invalid credentials"
}
```
---
### <a name="post_pending"></a>POST /files/pending

Create a pending file. 

**Requires** - 

Authorization header.

JSON - (Only JSON is supported in this API). Do not forget to set the Content-Type header as `application/json`

- recipients (json) - List of recipients with each recipient in this format - `[{"email": "pg@getsigneasy.com", "first_name": "P", "last_name": "ரூம் சர்வீஸ்"}, {"email": "abc@getsigneasy.com", "first_name": "A", "last_name": "BC"}]`
- original_file_id - The original file that the signature request should be created from.

**Optional** -

- message(str) - If the owner has specified a message along with the request.
- cc (json) - List of emails to be cced in this format - `[{"email": "pg@getsigneasy.com", "first_name": "P", "last_name": "ரூம் சர்வீஸ்"}, {"email": "abc@getsigneasy.com", "first_name": "A", "last_name": "BC"}]`


`POST /files/pending/` with request body - 

```
{
    "recipients": [
        {
            "email": "pg@getsigneasy.com",
            "first_name": "P",
            "last_name": "ரூம் சர்வீஸ்"
        },
        {
            "email": "pg@getsigneasy.com",
            "first_name": "P",
            "last_name": "ரூம் சர்வீஸ்"
        }
    ],
    "original_file_id": 3092402,
    "is_ordered": 1,
    "message": "ரூம் சர்வீஸ்ரூம் சர்வீஸ்ரூம் சர்வீஸ்ரூம் சர்வீஸ்ரூம் சர்வீஸ்",
    "cc": [
        {
            "email": "pg+cc1@getsigneasy.com",
            "first_name": "P",
            "last_name": "ரூம் சர்வீஸ்"
        },
        {
            "email": "pg+cc2@getsigneasy.com",
            "first_name": "P",
            "last_name": "ரூம் சர்வீஸ்"
        },
        {
            "email": "pg+cc3@getsigneasy.com",
            "first_name": "P",
            "last_name": "ரூம் சர்வீஸ்"
        }
    ],
    "platform" : "webapp",
    "app_version": "4.0.0.1"
}
```

*Success* - 201 

```json
{
    "pending_file_id": 345
}
```

*Failures* - Status code will be 200. 

- If an invalid original file id is used - status code of 401. 

```json
{
    "message": "Unauthorized",
    "error_code": "unauthorized_resource"
}
```

- If the user is not allowed to create a pending file.

```json
{
    "message": "User does not have access to create a pending file", 
    "error_code": "not_allowed"
}
```

---
### <a name="pending_decline"></a>POST /files/pending/<:id>/decline

API to be used for a recipient to decline signing a file. On success, an email to sent to the owner stating the same.

Only the recipient of this pending file who has not yet finalized this file can perform this action.

**Requires** 
- Authorization Header

Form fields or Query string (Optional)
- message (str) - Recipient can choose to send a message as to why they declined. `message` will be used, if present.

`POST /files/pending/69/decline`

*Success* - 

Status code - 204, no response body.

---
### <a name="pending_cancel"></a>POST /files/pending/<:id>/cancel

API to be used for an owner to cancel an existing pending file. An email will be sent to all recipients stating the same.

Only the pending file owner can perform this action.

**Requires** 
- Authorization Header

Form fields or Query string (Optional)
- message (str) - Owner can choose to send a message as to why they canceled. `message` will be used, if present.

`POST /files/pending/69/cancel`

*Success* - 

Status code - 204, no response body.

---

### <a name="pending_remind"></a>POST /files/pending/<:id>/remind

API to be used for an owner to remind the next recipient to sign the document. If it is not ordered, then all recipients who have not signed will get the reminder.

Only the pending file owner can perform this action.

**Requires** 
- Authorization Header

Form fields or Query string (Optional)
- message (str) - Owner can choose to send a message asking them to sign. If present, will be sent in the reminder email.

`POST /files/pending/69/remind`

*Success* - 

Status code - 204, no response body.

*Failures* - Status code will be 200. 

- If no recipient is available to be reminded 

```json
{
    "message": "No recipient available to remind",
    "error_code": "recipient_unavailable"
}
```