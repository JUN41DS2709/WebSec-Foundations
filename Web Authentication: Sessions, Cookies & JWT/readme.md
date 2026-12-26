# Web Authentication: Sessions, Cookies & JWT

#### THE PROBLEM

HTTP is a **stateless protocol**, which means it **does not inherently remember previous requests made by a user.**  
**every request here is independent**

**For example:**

1. The user visits `example.com/login`.
2. The user enters their username and password.
3. The server verifies the credentials, and the user successfully logs in.
4. After logging in, the user clicks on the Dashboard tab, triggering a new HTTP request.

Here's the problem: HTTP does not automatically maintain the authentication state between these requests. Therefore, the server cannot inherently recognize that the new Dashboard request belongs to the user who just logged in.

The server needs a mechanism to identify the user across multiple requests. This is where **sessions and session tokens** come into play.

#### THE SOLUTION

## SESSIONS

**A sessions is a temporary connection between a user and a web application**  
that allows the application to maintain the users authenticated state across multiple HTTP request

think of it like taking an admission in to a university

1. You submit your details and get admission.
2. The university gives you an ID card.
3. Whenever you enter the university, you show your ID card.
4. The university recognizes you and allows you to access your classes and facilities.

in a website :

- Taking admission = Logging in.
- ID card = Session token.
- University = Web application.
- Verifying ID card = Server verifying the session token.

Adv:  
session data is stored on the server making it more secure as sensitive information is not exposed on the client side

it is easy to invalidate sessions by manually expiring or destroying the session, ensuring users are logged out immediately

disadvantage:  
storing sessions data on the server can lead to scalability issues especially numbers of users or high traffic since you have to get data from database requests

## Sessions and Cookies

**session tokens are the key / identifier** and **cookies are the mechanism used by browser to store and send that value**

in web apps  
`set-cookie : abc123`

**session id** = cookie name  
**abc123** = session token ( value )

**cookie is the container and session token is the key stored inside it**  
A cookie can contain a session token, but not every cookie is a session cookie.

### What happens when a user logs out?

When a user logs out, the application should:

- Invalidate the user's server-side session.
- Remove or expire the session cookie in the browser
- Ensure that the old session token can no longer authenticate future requests.

**What if the application fails to invalidate the session?**

If the application only removes the session cookie from the browser but does not invalidate the corresponding server-side session, the old session token may remain valid.

If an attacker obtains this token, they may be able to reuse it to impersonate the legitimate user and access their account without knowing their username or password.

This can lead to unauthorized access and compromise the **CIA Triad**:

- **Confidentiality:** Exposure of the user's private information.
- **Integrity:** Unauthorized modification of the user's data.
- **Availability:** Disruption of the user's access to their account or resources.

This is an example of improper session invalidation, which can lead to session-related security vulnerabilities.

### why should pentesters care ?

A session token is effectively a temporary credential.

If an attacker obtains a valid session token, they may be able to impersonate the authenticated user without knowing their password.

This is why session management is a major part of web application security.

### JWT Authentication

- JWT stands for JSON Web Token
- is a compact token that carries calims about a user and is signed by the server

lets understand it by example

- lets assume you are in an airport and you are having a flight to america
- you go to check-in-counter ( server ) they verify your details (id/pwd) and hand over the boarding pass ( JWT token ) to you
- the boarding pass (JWT token) carries the claims(user info ) to your information and your flight time
- now you use that same boarding pass to pass gates, security checks and to enter in your flight

the JSON web token proves who you are and what you are allowed to do so systems can trust you without asking for your password again and again

#### JWT structure

- HEADER  
  defines the token type and algorithm used to sign the token

```json
{
"typ":"JWT",
"alg":"HS256"
}
```

- Payload  
  carries the claims (data ) about the user and other informations

```json
{
"userid":"JWT", 
"role":"HS256",
"exp":"17862646"
}
```

- signature  
  verifies the token integrity and authenticity using the header, payload and a secret or private key

```scss
HMACSHA256(
base64urlencode(header) + "." +
base63urlencode(payload),
secret
)
```

#### SESSIONS VS JWT

- **Session:** Server remembers who you are.
- **JWT:** Client carries a signed token that proves who you are.

| Sessions | JWT |
|---|---|
| Authentication data stored on server | Claims stored inside token |
| Browser stores Session ID | Client stores JWT |
| Server checks Session ID in session storage | Server verifies JWT signature |
| Stateful | Usually stateless |
| Can invalidate by deleting the session | Harder to invalidate before expiry |
| Session ID is just an identifier | JWT contains claims (user ID, expiry, etc.) |

**Simple example:**

Imagine you log in to Instagram.

- **Session:** Instagram gives your browser a session ID. Whenever you make a request, Instagram checks that ID against its session records.
- **JWT:** Instagram gives your client a signed token. Whenever you make a request, the server verifies the token to identify you.

session = server side authentication  
JWT = signed token containing authentication claims, usually verified without a database lookup

### JWT ADVANTAGES AND DISADVANTAGES

[+]

- stateless authentication : the server usually doesn't needs to store session information or lookup a session for every request
- scalability : multiple server can independently verifies JWTs using the same trusted signing configuration

[-]

- Difficult revocation : once issued a JWT generally remains valid until expiration unless additional revocation mechanism are implemented
- token theft : if an attacker steals a valid token they may impersonate the legitimate user
- XSS risk : if stored insecurely in browser malicious java scripts may steal it
