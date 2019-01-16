# Authentication

## Summary
Authentication is the process of verifying who the user is. There have been multiple standard encryption used at one time or another, however, once they are cracked they are of little value. The current standard is BCrypt which is available through NPM.

One-way hashing, or encrypting, is an encryption that can't be reversed - even by the provider of the original algorithm. This is improved upon by Salting, or the process of adding a Salt or Secret prior to encryption. The difficulty with non-Salted passwords is that they can often be guessed by running a list of common passwords through the same encryption method and comparing. Most common passwords are based on a dictionary word with some characters substituted. A computer is able to run a billion checks in just a few seconds, so that list is actually very small. Another note about Salt is that is will prevent the feasable use of rainbow-tables. Which is an old technology that pre-computes a large portion of the work.

Many encryption methods (SHA1, MD5) are fast. Which is part of the problem. When trying to crack these encryption a GPU or even CPU are able to process at such an extreme speed that the guessing game is worth the effort. This is where BCrypt enters the stage. BCrypt, and other password specific authentication one-way encryption are designed to be slow. Far slower that other methods, but fast enough that users wont notice. A lot is unknown about what BCrypt does, however, it is known that it uses Log_Rounds (logirithmic) to redo encryption in a loop adding additional information on (often the Secret or Salt to the front or back, and inverting it too). With this newly added security through slowness it would take 100x longer to run one attempt against a BCrypted password and that number only goes up the more Log_Rounds to set.

### Resources
- [Securing Passwords](http://dustwell.com/how-to-handle-passwords-bcrypt.html)
- [Basic Auth](https://en.wikipedia.org/wiki/Basic_access_authentication)
- [Intro to JWT](https://jwt.io/introduction/)
- [OWASP Auth Cheatsheet](https://www.owasp.org/index.php/Authentication_Cheat_Sheet)
#### Bookmarks
- [BCrypt Docs](https://www.npmjs.com/package/bcrypt)
- [JSONWebToken](https://www.npmjs.com/package/jsonwebtoken)