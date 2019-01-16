JWT
Signing and Unsigning

When using the token as part of your login attempt you can assign it as a Bearer. The header for this attempt is noted as Bearer. To verify this token we can use jwt library as jwt.verify( token, process.env.SECRET )

Ways to improve:
Expiration Date/Time
Rotating Secret "tokenseed"
One Time Use
Token Has IP
Session Collection