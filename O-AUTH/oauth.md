# OAuth 2.0 (Open Authorization)

## Definition

OAuth stands for **Open Authorization**. It is a secure way to allow third-party applications to access a user's data without sharing their passwords.

**OAuth 2.0 is an authorization framework that allows an application to access another application's resources without sharing the user's password.**

## Why Do We Need OAuth?

- Prevents applications from storing users' passwords.
- Limits what an application can do with user data.
- Supports secure Single Sign-On (SSO) integrations.

## Understanding OAuth with a Simple Example

Imagine you have a Spotify account and want to use a third-party music application.

That application asks:

"Can I access your Spotify playlists?"

You click **Allow**.

Spotify grants the application limited permission to access your playlists without revealing your Spotify password.

## Types of OAuth Tokens

### 1. Access Token (Short-lived)

- Used to access protected resources.
- Has limited permissions.
- Usually has an expiration time.

### 2. Refresh Token (Long-lived)

- Used to obtain a new access token.
- Helps maintain access without asking the user to authorize again.
- Must be stored securely.

### Example: Using an Access Token

```http
GET /api/playlists HTTP/1.1
Host: api.spotify.com
Authorization: Bearer ACCESS_TOKEN
```

## Real-World Example of OAuth (Sign in with Google)

Imagine visiting a website such as Netflix: https://www.netflix.com

When you want to create an account, Netflix generally provides you with two options:

### Option 1: Traditional Registration

- Enter your email address.
- Create a password.
- Provide the required information.
- Complete the registration process.

### Option 2: Sign in Using Google

Instead of manually entering your details, you choose **Continue with Google**.

Here's what happens behind the scenes:

1. Netflix redirects you to Google's login/authorization page.
2. Google authenticates you using your Google account.
3. Google asks for your consent to share the requested information with Netflix.
4. Once you approve, Google sends an authorization response to Netflix.
5. Netflix uses the information obtained through the sign-in process to identify you.
6. Netflix can then create an account or associate your existing account with your Google identity.

### What Makes This Interesting?

- You don't need to create a separate password for this sign-in process.
- You never share your Google password with Netflix.
- Google handles the authentication process.
- Netflix receives only the information and permissions granted through the integration.

**In simple words:**

OAuth allows an application to obtain authorized access to resources from another service without requiring the user to share their password.

## Advantages of OAuth

1. **No Password Sharing:** Users don't need to share their third-party account passwords with external applications.
2. **Convenience:** Users can access multiple applications without creating separate credentials for each one.
3. **Delegated Authorization:** Applications can access specific user resources without obtaining complete account access.
4. **Limited Permissions:** Scopes allow users to grant only the permissions an application requires.
5. **Revocable Access:** Users can revoke previously granted application permissions.

## Disadvantages of OAuth

1. **Token Theft:** If an attacker steals an access token, they may access protected resources within the token's permissions and lifetime.
2. **Misconfiguration:** Improper OAuth implementation can introduce security vulnerabilities.
3. **Third-Party Dependency:** Applications depend on external identity or authorization providers.
4. **Privacy Concerns:** Users may share personal information with third-party applications without fully understanding how it will be used.
5. **Account Takeover Risks:** Vulnerabilities in account linking or identity verification can allow attackers to gain unauthorized account access.
6. **Implementation Complexity:** Securely implementing OAuth requires understanding redirects, tokens, scopes, state validation, and other security mechanisms.
