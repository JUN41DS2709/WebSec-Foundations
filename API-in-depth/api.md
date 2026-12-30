# API (Application Programming Interface)

API stands for **Application Programming Interface**.

An API is an interface that allows two different software applications or systems to communicate and exchange information with each other.

It acts as a bridge between software systems, allowing them to interact without needing to know each other's internal implementation.

### Basic Architecture

```text
Frontend (Client)
       |
       |
      API
       |
       |
Backend (Server)
       |
       |
    Database
```

## Real-Life Example of an API

![API Real Life Example - Restaurant](images/api-restaurant-example.png)

Imagine you visit a restaurant.

There are three main components:

1. **You (Customer / Client Application):** You want to order food.
2. **Waiter (API):** Takes your order and communicates it to the kitchen.
3. **Kitchen (Server):** Prepares your food.

### How does it work?

- You tell the waiter what you want.
- The waiter communicates your request to the kitchen.
- The kitchen prepares your food.
- The waiter brings your food back.

Now replace these components:

| Restaurant | API World |
|---|---|
| Customer | Client application |
| Waiter | API |
| Kitchen | Server |
| Food order | API request |
| Prepared food | API response |

The waiter doesn't need to know how the kitchen prepares the food. Similarly, an application doesn't need to know the internal implementation of another application to use its API.

![API Communication Diagram](images/api-communication-diagram.png)

## How Does an API Actually Work?

Suppose you open a weather application and search for Mumbai's weather.

```text
                 Step 1: Client
       Weather application requests Mumbai's weather.
                         |
                         |
                   HTTP Request
                         |
                         v
                  Step 2: API
          Receives and processes the request.
                         |
                         v
                 Step 3: Server
       Retrieves the requested weather information.
                         |
                         |
                  HTTP Response
                         |
                         v
                  Step 4: Client
          Displays the weather information.


Client → Request → API/Server → Response → Client
```

The process:

1. The client sends an HTTP request to an API endpoint.
2. The API receives the request and processes it.
3. The server performs the required operation, such as retrieving information from a database or another service.
4. The server sends an HTTP response back to the client.
5. The client processes the response and displays the information.

## API REQUEST

An API request is a message sent by a client to an API asking it to perform an operation or provide information.

For example:

```http
GET https://api.example.com/users/101
```

- `GET` = HTTP method.
- `https://api.example.com` = API server address.
- `/users/101` = Endpoint (specific resource).

The server might respond with:

```json
{
  "id": 101,
  "name": "Junaid",
  "role": "Security Engineer"
}
```

This response is in JSON (JavaScript Object Notation) format, a commonly used format for exchanging data between applications.

### Four Important HTTP Methods

These methods tell the API what operation you want to perform.

| Method | Purpose | Example |
|---|---|---|
| POST | Create data | Register a new user |
| GET | Retrieve data | Get user details |
| PUT | Replace an existing resource | Replace user profile |
| DELETE | Delete data | Delete a user |

**Note:** PATCH is another commonly used HTTP method. Unlike PUT, which generally replaces a resource, PATCH is used to partially update it.

These methods are commonly associated with CRUD operations:

- C = Create (POST)
- R = Read (GET)
- U = Update (PUT/PATCH)
- D = Delete (DELETE)

## API KEY?

An **API key is a unique string of characters used to identify an application or client when it communicates with an API.**

It is like an identification card that an application presents when requesting access to an API.

For example, imagine you build a weather application that retrieves weather information from a weather service.

The weather service might provide you with an API key:

```ini
API_KEY = "abc123xyz789"
```

Your application sends this key along with its API request.

The API provider can use it to:

- Identify the application.
- Apply usage limits (rate limiting).
- Monitor API usage.
- Enforce access restrictions and permissions.

**Important:** An API key does not necessarily prove the identity of an individual user. It generally identifies the application or API consumer. Some APIs also require additional authentication.

### Working of an API Key

```text
              Your Application
             Wants weather information
                       |
                       |
             API Request + API Key
                       |
                       |
                  API Provider
                       |
                       |
             Validates the API Key
                       |
                       |
                Checks Permissions
                       |
                       |
                  API Response
        Returns information if authorized
        Otherwise, returns an error response.
```

### The Process

1. You register with an API provider.
2. The provider generates an API key.
3. You configure your application to use that key.
4. Your application sends API requests with the key.
5. The provider validates it and applies the relevant access controls.
6. The API returns the requested information or rejects the request.

### Where Is an API Key Sent?

There are different ways to send an API key.

**Method 1: HTTP Header (Commonly Recommended)**

```http
GET /api/weather HTTP/1.1
Host: example.com
X-API-Key: abc123xyz789
```

**Method 2: Authorization Header**

```http
GET /api/weather HTTP/1.1
Host: example.com
Authorization: Bearer abc123xyz789
```

**Note:** Bearer tokens and API keys are not necessarily the same thing, even though both can appear in the Authorization header.

**Method 3: URL Parameter**

```http
GET /api/weather?api_key=abc123xyz789
```

Putting API keys in URLs is generally discouraged because URLs can appear in browser history, server logs, proxy logs, and other places.

### Security Note

- Always use HTTPS when transmitting API keys.
- Never expose private API keys in public GitHub repositories.
- Avoid storing sensitive API keys directly in frontend JavaScript.
- Use environment variables or a backend server to protect private keys.
- If an API key is accidentally exposed, revoke or rotate it.

## Real API Request Example: Weather API

Suppose you build a weather application that retrieves weather information from WeatherAPI.

Here is an example of an actual API request:

```http
http://api.weatherapi.com/v1/current.json?key=71c4d9491f764e2e808120208263012&q=London&aqi=yes
```

Let's break it down:

| Component | Meaning |
|---|---|
| `http://` | Protocol |
| `api.weatherapi.com` | API server/domain |
| `/v1/current.json` | API endpoint |
| `key=...` | API key parameter |
| `q=London` | Location for which weather is requested |
| `aqi=yes` | Requests air quality information |

The API processes the request and returns current weather information, typically in JSON format.

**Note:** The API key used in this example is not sensitive and has already been revoked.

---

**Key Takeaway:** An API acts as an interface that allows different software applications to communicate. A client sends a request to an API endpoint, the server processes it, and a response is returned to the client.
