# SAME ORIGIN POLICY (SOP)

## 1. Introduction

The Same-Origin Policy (SOP) came first, introduced in [Netscape Navigator 2.02](https://en.wikipedia.org/wiki/Netscape_Navigator_2) **in 1995**, right after JavaScript debuted.

Same-Origin Policy is a browser security mechanism that restricts a webpage from accessing data or resources belonging to another origin.

Its primary purpose is to prevent malicious websites from accessing sensitive information belonging to other websites.

It is a core browser security rule that stops scripts on one website from reading private data on another website unless both share the exact same:

- **Scheme (Protocol)**
- **Host (Domain)**
- **Port**

### In Simple Words

A website should not be able to read sensitive data from another website opened in the same browser.

Browser may ek tab dusre tab ka data access nahi kar sakta.

---

## 2. What Is an Origin?

An origin consists of:

- URL
- Port
- Protocol

---

## 3. Example: Online Banking Security

Imagine you are logged into:

```text
https://bank.com
```

And you have an active banking session.

At the same time, you visit a malicious website:

```text
https://malicious.com
```

The malicious website contains JavaScript that attempts to access your banking page through an iframe.

### What Happens?

1. The malicious website attempts to load `bank.com` inside an iframe.
2. The browser may allow the banking page to load and display.
3. The malicious website's JavaScript attempts to read the banking page's HTML or DOM.
4. The browser compares the origins.
5. Since `malicious.com` and `bank.com` have different origins, SOP restricts JavaScript from accessing the bank's protected DOM.

### SOP Protection

The malicious website cannot freely read the banking page's protected content through that iframe.

**Important:** SOP does not necessarily prevent the malicious website from sending requests to the bank or performing other actions. Other security mechanisms are needed to address threats such as CSRF and clickjacking.

---

## 4. Technical Example

```javascript
// Malicious website

const bankFrame = document.getElementById("bank");

console.log(
    bankFrame.contentWindow.document.body.innerText
);
```

The browser throws a security exception when this attempts to access a cross-origin iframe's DOM.
