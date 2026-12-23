# Transport Layer Security (TLS)

TLS is a cryptographic protocol that encrypts data sent over networks.

It most visibly powers **HTTPS** in your browser, as well as email, messaging, VoIP, and VPNs.

## What Does TLS Do?

TLS provides three important security properties:

### 1. Confidentiality (C)
- Keeps outsiders from reading traffic while it is in transit.
- Prevents attackers from understanding intercepted communication.

### 2. Integrity (I)
- Detects modification or tampering of data along the way.
- Detects unauthorized modifications made to the data.

### 3. Authentication (A)
- Uses digital certificates (usually X.509 certificates issued by Certificate Authorities) to verify the identity of the server.
- Helps ensure that you are communicating with the intended and trusted source.

---

## TLS Handshake

Before exchanging data, the client and server need to agree on how to communicate securely.

They need to establish:

1. Which TLS version to use.
2. Which cryptographic algorithms to use.
3. How to establish shared encryption keys.
4. Whether the server is authentic.

**The process of establishing this secure connection is called the TLS Handshake.**

### Understanding the TLS Handshake: A Real-World Analogy

Think about two people meeting for the first time.

- **Person A:** Hello, let's communicate securely.
- **Person B:** Sure, these are the security methods I support.
- **Person A:** Great, let's agree on one.
- **Person B:** Here's proof of my identity.
- **Both:** Let's establish a secret key.
- **Both:** Now let's communicate privately.

---

## Steps Involved in the TLS Handshake

### 1. Client Hello

The browser sends a message to the server:

"Hello server! Here are the TLS versions, cipher suites, and other cryptographic options I support."

### 2. Server Hello

The server responds:

"Hello! I've selected the cryptographic options we'll use for communication."

### 3. Server Certificate

The server sends its digital certificate.

The certificate contains information about the server's identity and its public key.

Think of it as the server's **digital identity card**.

### 4. Client Verifies the Certificate

The browser checks:

- Is the certificate issued by a trusted CA?
- Does it belong to the website I'm visiting?
- Is it still valid?
- Is the certificate chain trustworthy?

If everything checks out, the browser trusts the server's identity.

### 5. Key Exchange

Now the client and server need to establish a shared secret.

They exchange the necessary cryptographic information to independently calculate the same shared secret.

An important concept here is **Diffie-Hellman Key Exchange**.

The shared secret is never directly transmitted over the network.

### 6. Session Key Generation

Both client and server use the shared secret and handshake information to derive symmetric encryption keys.

Now both sides have the necessary keys to encrypt and decrypt communication.

### 7. Client Finished

The client sends a Finished message to confirm that the handshake is valid and that the handshake messages haven't been tampered with.

### 8. Server Finished

The server verifies the client's Finished message and sends its own Finished message.

The client verifies it.

### 9. Secure Communication Begins

Both parties have successfully established the secure connection.

They can now exchange encrypted application data.

obsidian://open?vault=HACKING&file=Pasted%20image%2020261223180313.png

---

## Quick Revision

| Concept | Purpose |
|---|---|
| Confidentiality | Prevents outsiders from reading data. |
| Integrity | Detects unauthorized data modification. |
| Authentication | Verifies the server's identity. |
| Client Hello | Client proposes supported security options. |
| Server Hello | Server selects security options. |
| Server Certificate | Provides proof of server identity. |
| Certificate Verification | Client validates the server's certificate. |
| Key Exchange | Establishes a shared secret. |
| Session Key Generation | Derives symmetric encryption keys. |
| Finished Messages | Verify handshake integrity and completion. |

**Key Takeaway:** TLS establishes an encrypted and authenticated communication channel between a client and a server, protecting data exchanged over an untrusted network.
