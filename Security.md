# Context
Context can be stored on the server.
Drawbacks
1. Load balancing becomes difficult.
2. Memory can become a bottle neck.

Other option can be to store the context on the client.
1. Allows the server to be stateless.


# Authentication




# Authorization

Client side Tokens
jwt tokens- https://jwt.io/
HS256 - HMAC of SHA256 - which is the algorithm to sign the token
sign(data, key) -> signature
sign(data,key) {
  encrypt(hash(data), key)
}
Properties of signature
1. one-way cannot be reversed
2. will be same for same data and key
3. will different if data changes
4. not possible to spoof the signature.


Sequence diagram
1. Client enters username, password
2. Server looks up the username password in DB.
3a. If username invalid, return 404. If password invalid return 403.
3b. If valid return a JWT signed using a private key. 
4. Client stores the JWT for future use.
  - If browser, the JWT can be returned in a cookie and the browser were automatically use it in the future requests.
  - For all other cases, the client needs to maintain a DB.
5. In all future requests, the client will put the JWT in header.
6. Server will validate the JWT. It will use the info in the token to provide the relevant info.

Server-Side Tokens

1. Client enters username and password.
2. Server looks up the username and password in DB.
3a. If username invalid, return 404. If password invalid return 403.
3b. Generate a random string and store it in a server-side DB  (token, uuid)
4. Return the token to the client.
5. Client will save the token and reuse it in all future requests.
6. Server will lookup the token in DB to validate the token.

Pros/Cons
1. Crypto tokens (like jwt) use less storage as compared to SST.
2. Crypto tokens use more CPU as compared to SST.
3. Crypto token incur lower latency for validation.
4. SST tokens can be invalidated easily.

