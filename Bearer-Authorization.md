# Bearer Authorization
## [Intro to JWT](https://jwt.io/introduction/)
- A compact and self-contained way for securely transmitting information between parties as a JSON object
- Can be verified and trusted because it is digitally signed
- Signed tokens can verify the integrity of the claims contained within it
- When should you use JSON Web Tokens?
   - Authorization
   - Information Exchange
- What is the JSON Web Token structure?
   - Header
   - Payload
   - Signature

## [Are JWTs secure?](https://stackoverflow.com/questions/27301557/if-you-can-decode-jwt-how-are-they-secure)
- If a token is signed, but not encrypted, everyone can read the contents of the token, but when you don't know the private key, you can't change it

## Additional Resources
- [ Jsonwebtoken Docs](https://www.npmjs.com/package/jsonwebtoken)