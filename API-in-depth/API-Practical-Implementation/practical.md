# API Practical Implementation – Weather App

## Overview

For this practical, I built a simple weather application using **WeatherAPI.com** to understand how APIs work in a real-world scenario.

The idea is simple: the application takes a city name as input, sends an API request along with an API key to the WeatherAPI server, retrieves the weather information, and displays the results on the application.

I also used **Burp Suite** to capture and inspect the HTTP request and response travelling between the application and the API server. Later, I experimented with API key revocation to understand how the API handles invalid credentials.

### Technologies & Tools Used

- HTML
- CSS
- JavaScript
- WeatherAPI.com
- VS Code
- Burp Suite

---

## Step 1 – Getting an API Key

I started by visiting [WeatherAPI.com](https://www.weatherapi.com/), a service that provides weather information through its API.

I created an account and obtained a free API key.

The service also provides an API URL that we can use to retrieve weather information.

Here's an example of the API request URL generated for my application:

```http
http://api.weatherapi.com/v1/current.json?key=YOUR_API_KEY&q=London&aqi=yes
```

Here, `YOUR_API_KEY` represents the API key provided by WeatherAPI.

**Image 1 – WeatherAPI website / account**

![Image 1](images/step-1-weatherapi.png)

**Image 2 – API key and generated request URL**

![Image 2](images/step-1-api-key.png)

---

## Step 2 – Creating the Weather Application

Next, I created a simple weather application using HTML, CSS, and JavaScript.

The application takes a city name as input and displays its weather information.

**Image 3 – Weather application source code**

![Image 3](images/step-2-application-code.png)

---

## Step 3 – Integrating the API

Now comes the interesting part: connecting the application to the WeatherAPI service.

I integrated the API request into the JavaScript code so that whenever a user enters a city name, the application sends a request to the WeatherAPI server using the API key.

The server processes the request and returns the weather information in JSON format, which JavaScript then processes and displays on the application.

In simple terms:

```text
User enters city name
        |
        v
JavaScript sends API request
        |
        v
WeatherAPI server
        |
        v
API processes the request
        |
        v
JSON response received
        |
        v
Weather information displayed
```

**Image 4 – API integration in JavaScript**

![Image 4](images/step-3-api-integration.png)

---

## Step 4 – Running and Testing the Application

The application is ready!

I ran it locally using the VS Code Live Server extension.

The application was accessible through:

```text
http://127.0.0.1:5500/
```

**Image 5 – Weather application UI**

![Image 5](images/step-4-weather-app.png)

Now let's test whether everything works as expected.

I'll use **London** as an example.

**Image 6 – Entering London as the city**

![Image 6](images/test-london-input.png)

After entering the city name, the application starts fetching the weather information.

**Image 7 – Fetching weather information**

![Image 7](images/test-fetching.png)

And boom! Here are the results for London.

The application currently displays a temperature of **8.6°C**, along with other information such as wind speed, humidity, and local time.

**Image 8 – Weather results for London**

![Image 8](images/test-london-results.png)

I tested the application with a few more city names to check whether it consistently retrieved and displayed the weather information.

**Image 9 – Additional application test**

![Image 9](images/test-city-1.png)

**Image 10 – Additional application test**

![Image 10](images/test-city-2.png)

The application seems to be working as expected!

But that's just the frontend. Let's see what's actually happening behind the scenes.

---

## Step 5 – Inspecting API Traffic Using Burp Suite

For a closer look at the communication between my application and the WeatherAPI server, I decided to use **Burp Suite**.

The objective was to capture the HTTP request sent by the application and inspect the corresponding server response.

I opened Burp Suite, configured my browser to use its proxy, and enabled Proxy Intercept.

Let's try searching for London again.

**Image 11 – Entering London again**

![Image 11](images/burp-london-input.png)

As soon as I submit the city name, the application starts fetching the weather information.

**Image 12 – Application waiting for the API response**

![Image 12](images/burp-fetching.png)

However, the application won't receive the response while Burp Suite Intercept is holding the request.

Let's switch to Burp Suite.

Here we can see the outgoing request captured by the proxy!

**Image 13 – Captured API request in Burp Suite**

![Image 13](images/burp-captured-request.png)

I forwarded the captured request to **Repeater** so that I could inspect and resend it manually.

Here's the captured request in Repeater.

**Image 14 – Captured request in Repeater**

![Image 14](images/burp-repeater-request.png)

### Inspecting the HTTP Request

Let's take a closer look at the request.

```http
GET /v1/forecast.json?key=YOUR_API_KEY&q=london&days=1&aqi=yes HTTP/2
Host: api.weatherapi.com
User-Agent: Mozilla/5.0
Accept: */*
Accept-Language: en-US,en;q=0.9
Referer: http://127.0.0.1:5500/
Origin: http://127.0.0.1:5500
```

*Note: The request above is simplified for readability. The original request also contains additional browser-generated headers.*

A few interesting things to notice:

- `GET` – The HTTP method used to retrieve information.
- `/v1/forecast.json` – The API endpoint being requested.
- `key` – The API key used by the application.
- `q=london` – The requested location.
- `days=1` – Requests a one-day forecast.
- `aqi=yes` – Requests air quality information.
- `Host` – The API server receiving the request.
- `Origin` – Identifies the origin of the browser request.

**Image 15 – Detailed HTTP request**

![Image 15](images/burp-request-details.png)

### Inspecting the HTTP Response

Now let's look at the server's response.

After sending the request through Repeater, we receive a successful response.

The response contains:

```http
HTTP/2 200 OK
Content-Type: application/json
```

A `200 OK` status code indicates that the server successfully processed the request.

**Image 16 – API response with HTTP 200 status code**

![Image 16](images/burp-response-200.png)

The response body contains the requested information in JSON format.

**Image 17 – API response data in JSON**

![Image 17](images/burp-json-response.png)

Here's an example of some of the information returned:

```json
{
  "location": {
    "name": "London",
    "region": "City of London, Greater London",
    "country": "United Kingdom",
    "lat": 51.5171,
    "lon": -0.1062,
    "tz_id": "Europe/London",
    "localtime": "2026-12-30 12:15"
  },
  "current": {
    "temp_c": 8.6,
    "temp_f": 47.4,
    "is_day": 1,
    "condition": {
      "text": "Patchy rain nearby"
    },
    "wind_mph": 9.4,
    "wind_kph": 15.1,
    "wind_degree": 240
  }
}
```

This is only a simplified representation of the response.

As we can see, the server returns structured information containing location details, temperature, weather conditions, and other useful data.

This is exactly what our frontend application receives and processes to display the weather information.

Now we have a better understanding of what's happening behind the scenes!

---

## Step 6 – Experimenting with API Key Revocation

Now let's experiment a little further.

I wanted to understand what happens when an API key becomes invalid.

For this, I went back to my WeatherAPI account and decided to regenerate my existing API key.

Regenerating the key invalidates the previous key after the provider's stated transition period.

Here's the current API key before regeneration.

**Image 18 – Existing API key**

![Image 18](images/api-key-before.png)

After clicking the regenerate option, WeatherAPI displayed a confirmation popup:

**Image 19 – API key regeneration confirmation**

![Image 19](images/api-key-confirmation.png)

The popup stated:

> Generate a new value for your main key? The current value stops working within a few minutes.

I clicked OK to confirm the operation.

The previous API key was successfully invalidated, and a new key was generated.

**Image 20 – API key regeneration confirmation / success**

![Image 20](images/api-key-revoked.png)

**Image 21 – Newly generated API key**

![Image 21](images/new-api-key.png)

### Testing the Old API Key

Now comes the interesting part.

I returned to Burp Suite Repeater, where I still had the previously captured request containing the old API key.

I clicked Send to check whether the request would still work.

And here's the result!

**Image 22 – Sending the request with the previous API key**

![Image 22](images/old-api-key-request.png)

Instead of receiving the weather information, the server returned:

```http
HTTP/2 401 Unauthorized
```

The response indicated that the API key was invalid.

**Image 23 – 401 Unauthorized response**

![Image 23](images/invalid-api-key-response.png)

This confirms that the previous API key could no longer be used to access the API.

A small experiment, but a useful demonstration of how API authentication and key revocation work!

---

## Key Takeaways

Through this practical implementation, I got hands-on experience with:

- Obtaining and integrating an API key into a JavaScript application.
- Sending HTTP GET requests to an external API.
- Understanding API endpoints, query parameters, and HTTP headers.
- Receiving and processing JSON responses.
- Using Burp Suite Proxy to intercept HTTP requests.
- Using Burp Suite Repeater to manually resend and inspect requests.
- Understanding HTTP response status codes such as `200 OK` and `401 Unauthorized`.
- Testing API key revocation and observing how invalid credentials are handled.

### Final Thoughts

This practical helped me understand APIs beyond just their theoretical definitions.

Instead of simply reading about how APIs work, I built a small application, integrated a real API, captured its traffic using Burp Suite, inspected the request and response, and experimented with API key revocation.

It was a good hands-on exercise to understand how applications communicate with external services and how API authentication works behind the scenes.

**More practical experiments coming soon!**
