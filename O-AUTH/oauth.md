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

1. Netflix redirects you to Google's login/
