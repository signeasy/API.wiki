**Fetching files**

- [GET /files](#get_files)
- [GET /files/original](#get_originals)
- [GET /files/original/<:id>](#get_original)
- [GET /files/signed](#get_signeds)
- [GET /files/signed/<:id>](#get_signed)
- [GET /files/pending](#get_pendings)
- [GET /files/pending/<:id>](#get_pending)

**Downloading files**

- [GET /files/original/<:id>/download/](#download_file)
- [GET /files/signed/<:id>/download/](#download_file)
- [GET /files/pending/<:id>/download/](#download_file)

**Creating files**

- [POST /files/original/](#post_original)
- [POST /files/signed/](#post_signed)
- [POST /files/signed/<:id>/reimport](#reimport_file)
- [POST /files/original/google](#post_original_google)

**Updating files**

- [PUT /files/original/<:id>](#put_original)
- [PUT /files/signed/<:id>](#put_signed)

**Deleting files**

- [DELETE /files](#consolidated_delete) 
- [DELETE /files/original/<:id>](#delete_file) 
- [DELETE /files/signed/<:id>](#delete_file) 
- [DELETE /files/original/](#multi_delete_file) 
- [DELETE /files/signed/](#multi_delete_file) 

**Pending file Actions**
- [GET /files/pending/status](#get_pending_status)
- [POST /files/pending](#post_pending)
- [POST /files/pending/<:id>/decline](#pending_decline)
- [POST /files/pending/<:id>/cancel](#pending_cancel)
- [POST /files/pending/<:id>/remind](#pending_remind)
- [POST /files/pending/<:id>/finalize/annotation](#pending_annotate)
- [POST /files/pending/<:id>/finalize](#pending_finalize)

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
### <a name="get_files"></a>GET /files

Retreives all the files of a user.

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

---
### <a name="get_originals"></a>GET /files/original

Retrieve information about all the original file of a user.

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

### <a name="get_pendings"></a>GET /files/pending

Retrieve information about all the pending files of a user, including all the pending files where s/he is the owner and recipient
This API returns a response irrespective of whether the pending file is complete, incomplete, canceled or recipient_declined. 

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