**Register Callback URL**

Currently callback urls will be registered on a per client basis. Please contact pg@getsigneasy.com to avail the beta feature.

**Callback Header**

Include this header to trigger callbacks.

``` X-Client-ID : 5igAbZSN2rIdsfMJ0dv8QTSF1ZwSWRtefq5sdfl ```


**Account** 
Account creation and verification. 

- [Account created](#account_created)
- [Account activated](#account_activated)

**Self Sign**
Self signing a document

- [Self Signed Document](#self_sign)

**Request Signature**
Request Signature related events

- [RS initiated](#rs_init)
- [RS signers invited](#rs_invited)
- [RS signer viewed](#rs_signer_viewed)
- [RS signer signed](#rs_signer_signed)
- [RS signer declined](#rs_signer_declined)
- [RS sender canceled](#rs_signer_canceled)
- [RS sender reminded](#rs_signer_reminded)
- [RS sender completed](#rs_signer_completed)

---
### <a name="account_created"></a> Account created

*Callback Payload* - 

```json
{  
   "data":{  
      "user_id":13
   },
   "metadata":{  
      "event_user":"anish.hegde+oauth9@getsigneasy.com",
      "event_type":"account.created",
      "client_id":"teFUvfMU7UZb95ICJNxQ3HQ1L4XZ4tfVwvIZ9m1s"
   }
}
```

---
### <a name="account_activated"></a> Account activated

*Callback Payload* - 

```json
{  
   "data":{  
      "user_id":14
   },
   "metadata":{  
      "event_user":"anish.hegde+oauth10@getsigneasy.com",
      "event_type":"account.activated",
      "client_id":null
   }
}

```

---
### <a name="self_sign"></a> Self Sign

*Callback Payload* - 

```json
{  
   "data":{  
      "pending_file":null,
      "user_id":716389,
      "name":"hello_05_Sep_2017-134723.pdf",
      "checksum":"eaae8847ba4b579f0c404cc51ea4aa0a2b4cc828099ead9c8ff9c68f0abd4e38",
      "created_time":1504619243,
      "last_modified_time":1504619243,
      "id":1105575
   },
   "metadata":{  
      "event_user":"anish.hegde+devoauth@getsigneasy.com",
      "event_type":"document.signed",
      "client_id":null
   }
}

```

---
### <a name="rs_init"></a> RS initiated

*Callback Payload* - 

```json
{  
   "data":{  
      "status":"incomplete",
      "last_name":"hegde",
      "recipients":[  
         {  
            "status":"not_viewed",
            "first_name":"",
            "last_name":"",
            "order_id":1,
            "last_modified_time":1504608936,
            "recipient_user_id":2,
            "recipient_id":51,
            "created_time":1504608936,
            "email":"anish.hegde+1@getsigneasy.com"
         },
         {  
            "status":"not_viewed",
            "first_name":"",
            "last_name":"",
            "order_id":2,
            "last_modified_time":1504608936,
            "recipient_user_id":3,
            "recipient_id":52,
            "created_time":1504608936,
            "email":"anish.hegde+2@getsigneasy.com"
         }
      ],
      "is_ordered":0,
      "has_markers":0,
      "last_modified_time":1504608936,
      "created_time":1504608936,
      "id":26,
      "first_name":"anish",
      "user_id":1,
      "name":"Try it now - demo.pdf",
      "next":51,
      "email":"anish.hegde@getsigneasy.com"
   },
   "metadata":{  
      "event_user":"anish.hegde@getsigneasy.com",
      "event_type":"rs.initiated",
      "client_id":"teFUvfMU7UZb95ICJNxQ3HQ1L4XZ4tfVwvIZ9m1s"
   }
}

```

---
### <a name="rs_invited"></a> RS signers invited

*Callback Payload* - 

```json
{  
   "data":{  
      "status":"incomplete",
      "owner_first_name":null,
      "user_id":15,
      "name":"Try it now - demo.pdf",
      "recipients":[  
         {  
            "status":"not_viewed",
            "first_name":"",
            "last_name":"",
            "order_id":1,
            "last_modified_time":1504617800,
            "recipient_user_id":2,
            "recipient_id":61,
            "created_time":1504617800,
            "email":"anish.hegde+1@getsigneasy.com"
         },
         {  
            "status":"not_viewed",
            "first_name":"",
            "last_name":"",
            "order_id":2,
            "last_modified_time":1504617800,
            "recipient_user_id":3,
            "recipient_id":62,
            "created_time":1504617800,
            "email":"anish.hegde+2@getsigneasy.com"
         }
      ],
      "owner_last_name":null,
      "next":61,
      "created_time":1504617800,
      "email":"anish.hegde+oauth11@getsigneasy.com",
      "last_modified_time":1504617800,
      "has_markers":0,
      "is_ordered":0,
      "id":31
   },
   "metadata":{  
      "event_user":"anish.hegde+2@getsigneasy.com",
      "event_type":"rs.link_sent",
      "client_id":null
   }
}
```

---
### <a name="rs_signer_viewed"></a> RS signer viewed

*Callback Payload* - 

```json
{  
   "data":{  
      "status":"incomplete",
      "owner_first_name":null,
      "user_id":15,
      "name":"Try it now - demo.pdf",
      "recipients":[  
         {  
            "status":"not_viewed",
            "first_name":"",
            "last_name":"",
            "order_id":1,
            "last_modified_time":1504613658,
            "recipient_user_id":2,
            "recipient_id":57,
            "created_time":1504613658,
            "email":"anish.hegde+1@getsigneasy.com"
         },
         {  
            "status":"viewed",
            "first_name":"",
            "last_name":"",
            "order_id":2,
            "last_modified_time":1504613683,
            "recipient_user_id":3,
            "recipient_id":58,
            "created_time":1504613658,
            "email":"anish.hegde+2@getsigneasy.com"
         }
      ],
      "owner_last_name":null,
      "next":57,
      "created_time":1504613658,
      "email":"anish.hegde+oauth11@getsigneasy.com",
      "last_modified_time":1504613658,
      "has_markers":0,
      "is_ordered":0,
      "id":29
   },
   "metadata":{  
      "event_user":"anish.hegde+2@getsigneasy.com",
      "event_type":"rs.viewed",
      "client_id":null
   }
}

```

---
### <a name="rs_signer_signed"></a> RS signer signed

*Callback Payload* - 

```json
{  
   "data":{  
      "status":"incomplete",
      "owner_first_name":null,
      "user_id":15,
      "name":"Try it now - demo.pdf",
      "recipients":[  
         {  
            "status":"not_viewed",
            "first_name":"",
            "last_name":"",
            "order_id":1,
            "last_modified_time":1504613658,
            "recipient_user_id":2,
            "recipient_id":57,
            "created_time":1504613658,
            "email":"anish.hegde+1@getsigneasy.com"
         },
         {  
            "status":"finalized",
            "first_name":"",
            "last_name":"",
            "order_id":2,
            "last_modified_time":1504613747,
            "recipient_user_id":3,
            "recipient_id":58,
            "created_time":1504613658,
            "email":"anish.hegde+2@getsigneasy.com"
         }
      ],
      "owner_last_name":null,
      "next":57,
      "created_time":1504613658,
      "email":"anish.hegde+oauth11@getsigneasy.com",
      "last_modified_time":1504613658,
      "has_markers":0,
      "is_ordered":0,
      "id":29
   },
   "metadata":{  
      "event_user":"anish.hegde+2@getsigneasy.com",
      "event_type":"rs.signed",
      "client_id":null
   }
}

```

---
### <a name="rs_signer_declined"></a> RS signer declined

*Callback Payload* - 

```json
{  
   "data":{  
      "status":"recipient_declined",
      "last_name":"hegde",
      "recipients":[  
         {  
            "status":"not_viewed",
            "first_name":"",
            "last_name":"",
            "order_id":1,
            "last_modified_time":1504612408,
            "recipient_user_id":2,
            "recipient_id":53,
            "created_time":1504612408,
            "email":"anish.hegde+1@getsigneasy.com"
         },
         {  
            "status":"declined",
            "first_name":"",
            "last_name":"",
            "order_id":2,
            "last_modified_time":1504612431,
            "recipient_user_id":3,
            "recipient_id":54,
            "created_time":1504612408,
            "email":"anish.hegde+2@getsigneasy.com"
         }
      ],
      "is_ordered":0,
      "has_markers":0,
      "last_modified_time":1504612431,
      "created_time":1504612408,
      "id":27,
      "first_name":"anish",
      "user_id":1,
      "name":"Try it now - demo.pdf",
      "next":null,
      "email":"anish.hegde@getsigneasy.com"
   },
   "metadata":{  
      "event_user":"anish.hegde+2@getsigneasy.com",
      "event_type":"rs.declined",
      "client_id":null
   }
}
```

---
### <a name="rs_signer_canceled"></a> RS sender canceled

*Callback Payload* - 

```json
{  
   "data":{  
      "status":"canceled",
      "owner_first_name":null,
      "user_id":15,
      "name":"Try it now - demo.pdf",
      "recipients":[  
         {  
            "status":"not_viewed",
            "first_name":"",
            "last_name":"",
            "order_id":1,
            "last_modified_time":1504613658,
            "recipient_user_id":2,
            "recipient_id":57,
            "created_time":1504613658,
            "email":"anish.hegde+1@getsigneasy.com"
         },
         {  
            "status":"finalized",
            "first_name":"",
            "last_name":"",
            "order_id":2,
            "last_modified_time":1504613747,
            "recipient_user_id":3,
            "recipient_id":58,
            "created_time":1504613658,
            "email":"anish.hegde+2@getsigneasy.com"
         }
      ],
      "owner_last_name":null,
      "next":null,
      "created_time":1504613658,
      "email":"anish.hegde+oauth11@getsigneasy.com",
      "last_modified_time":1504613945,
      "has_markers":0,
      "is_ordered":0,
      "id":29
   },
   "metadata":{  
      "event_user":"anish.hegde+oauth11@getsigneasy.com",
      "event_type":"rs.voided",
      "client_id":null
   }
}
```

---
### <a name="rs_signer_reminded"></a> RS sender reminded

*Callback Payload* - 

```json
{  
   "data":{  
      "status":"incomplete",
      "owner_first_name":null,
      "user_id":15,
      "name":"Try it now - demo.pdf",
      "recipients":[  
         {  
            "status":"not_viewed",
            "first_name":"",
            "last_name":"",
            "order_id":1,
            "last_modified_time":1504614019,
            "recipient_user_id":2,
            "recipient_id":59,
            "created_time":1504614019,
            "email":"anish.hegde+1@getsigneasy.com"
         },
         {  
            "status":"not_viewed",
            "first_name":"",
            "last_name":"",
            "order_id":2,
            "last_modified_time":1504614019,
            "recipient_user_id":3,
            "recipient_id":60,
            "created_time":1504614019,
            "email":"anish.hegde+2@getsigneasy.com"
         }
      ],
      "owner_last_name":null,
      "next":59,
      "created_time":1504614019,
      "email":"anish.hegde+oauth11@getsigneasy.com",
      "last_modified_time":1504614019,
      "has_markers":0,
      "is_ordered":0,
      "id":30
   },
   "metadata":{  
      "event_user":"anish.hegde+oauth11@getsigneasy.com",
      "event_type":"rs.reminded",
      "client_id":null
   }
}

```

---
### <a name="rs_signer_completed"></a> RS sender completed

*Callback Payload* - 

```json
{  
   "data":{  
      "user_id":15,
      "signed_file_id":"33",
      "id":30
   },
   "metadata":{  
      "event_user":null,
      "event_type":"rs.completed",
      "client_id":null
   }
}