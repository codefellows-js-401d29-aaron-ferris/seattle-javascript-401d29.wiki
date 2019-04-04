![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 4/3/2019  

### JWT or JSON Web Token
* method of tranmitting information between 2 entities
* self-contained
* compact
* can be digitally signed with a secret (HMAC algorithm)
* can be signed with a key pair(RSA, ECDSA)
* commonly used for authorization

### Parts
* Header
  * Type of token (typ)
  * Signing algorithm (alg)
* Payload
  * Registered claims (Not required but recommended)
  * Public claim - define din IANA JSON web token Registry 
  * Private Claims - shares info between parties
* Signature
  * encoded header
  * encoded payload
  * secret
  * algorithm in header