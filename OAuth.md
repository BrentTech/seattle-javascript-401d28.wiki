# OAuth

## Summary
OAuth2 is an authentication and authorization protocol, well, more like a standard. It involved a third-party client that assist in validating the user through a series of handshakes. The result is a validated token that allows the bearer to access secured API's. The client requests information from the API server, or other service, and their request is put through an authorization server. This server may be the same server as the API server in smaller applications.

OAuth2 specified specific redirect URLs that after verification the application may redirect the user to, as well as a set scope. The scope of the OAuth2 is what aspects of the users account the application will have access to. This can be as small as the users basic profile information and email or a large as everything the user has ever done on that authorizing account.

### Resources
- [OAuth2 Simplified](https://aaronparecki.com/oauth-2-simplified/)
- [Google OAuth2 Docs](https://developers.google.com/identity/protocols/OAuth2)
- [Google OAuth Server Side](https://developers.google.com/identity/protocols/OAuth2WebServer)
- [Google OpenId Docs](https://developers.google.com/identity/protocols/OpenIDConnect)
- [OAuth Wiki](https://en.wikipedia.org/wiki/OAuth)