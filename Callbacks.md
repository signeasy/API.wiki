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
- [RS signers invited](#rs_init)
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

