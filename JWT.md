# JWT

## Summary
JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. The transfer secured with a digital signature. The structure of a JWT is Header, Payload, and Signature. The signature includes a secret (or Salt, in some languages) that is paired prior to encryption. Without this secret, which is symmetrical, so the receiving party is able to decrypt the full JWT. It should be noted that JWT can be viewed easily and parts can be decrypted. However, any alteration would result in a signature change and the recipient will be alerted to the change.

### Resources
- [Intro to JWT](https://jwt.io/introduction/)
- [Are JWTs Secure?](https://stackoverflow.com/questions/27301557/if-you-can-decode-jwt-how-are-they-secure)