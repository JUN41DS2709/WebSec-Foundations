# Same-Origin Policy (SOP) – Practical Lab

## Objective

To understand how browsers enforce Same-Origin Policy and prevent JavaScript on one origin from accessing another origin's protected DOM.

## Lab Setup

We created two local websites:

- **Website A (Attacker):** `http://localhost:8000`
- **Website B (Trusted Bank):** `http://localhost:8001`

---

## 1. Created the Trusted Bank Website

**File:** `site-b/index.html`

```html
<!DOCTYPE html>
<html>
<body>
    <h1>My Bank</h1>
    <p>Account holder: Junaid</p>
    <p>Balance: ₹50,000</p>
</body>
</html>
```

## 2. Created the Attacker Website

**File:** `site-a/index.html`

```html
<!DOCTYPE html>
<html>
<body>

<h1>Attacker Website</h1>

<iframe id="bank" src="http://localhost:8001"></iframe>

<script>
const bank = document.getElementById("bank");

bank.onload = function() {
    try {
        const data = bank.contentWindow.document.body.innerText;
        console.log("Access successful:", data);
    } catch (error) {
        console.error("SOP BLOCKED ACCESS:", error);
    }
};
</script>

</body>
</html>
```

## 3. Started the Servers

**Terminal 1:**

```bash
cd ~/sop-lab/site-a
python3 -m http.server 8000
```
![SOP Practical Lab](images/terminal1.png)

![SOP Practical Lab](images/attacker_website.png)

**Terminal 2:**

```bash
cd ~/sop-lab/site-b
python3 -m http.server 8001
```
![SOP Practical Lab](images/terminal2.png)

![SOP Practical Lab](images/trusted_website.png)

Opened `http://localhost:8000` in Firefox and checked the Developer Console.

![SOP Practical Lab](images/blocked.png)

## 4. Observation

- The Trusted Bank website successfully loaded inside the iframe.

![SOP Practical Lab](images/trusted_website.png)

- However, the attacker's JavaScript could not read its HTML/DOM.
- Firefox displayed a `DOMException` because the two websites had different origins.

![SOP Practical Lab](images/blocked_1.png)
 

**Reason:** Both websites used HTTP and the same hostname (`localhost`), but their ports were different (8000 and 8001). Therefore, they were cross-origin.

## 5. Same-Origin Experiment

We created another page called `test.html` inside Website A and loaded it into the iframe:

```html
<iframe id="bank" src="/test.html"></iframe>
```

Both pages now shared the same origin:

```text
http://localhost:8000
```

**Result:** JavaScript successfully accessed the iframe's DOM.

---

## Final Learning

This experiment helped me understand that:

- SOP is enforced by the browser.
- Different ports create different origins.
- A cross-origin iframe can load and display its content, but JavaScript cannot freely access its DOM.
- Same-origin pages can access each other's DOM, subject to other browser security restrictions.

**Key takeaway:** SOP protects data access between different origins; it does not block every cross-origin request or resource from loading.

**Note:** Note: Cross-origin iframe embedding is generally allowed by browsers. This means a website can load and visually display another website inside an iframe. However, Same-Origin Policy prevents the embedding website's JavaScript from accessing the embedded website's protected DOM. In our experiment, the trusted bank website was successfully rendered inside the attacker's iframe, but the attacker could not read its account information through JavaScript
