## What is SSL?
SSL is an **encryption-based security protocol** originally developed by Netscape in 1995. Its purpose was to provide three critical aspects of secure communication over the web:
1.  **Privacy** – Encrypting data so that unauthorized parties cannot read it.
2.  **Authentication** – Ensuring that the parties communicating are who they claim to be.
3.  **Data Integrity** – Preventing data from being altered in transit.

Although SSL itself is no longer in use, its successor, **TLS (Transport Layer Security)**, has taken over. However, many still refer to TLS as SSL due to historical reasons.

### How SSL/TLS Works
To understand why SSL/TLS is so essential, let’s go through its working process.
1.  **Encryption** – When a user accesses a website with SSL/TLS, their browser and the website establish an encrypted connection. Any data transmitted (passwords, credit card numbers, personal details) is scrambled so that attackers cannot understand it.

2.  **Handshake Process** – Before the actual data transmission begins, SSL performs an **authentication process called a handshake**. This ensures that the browser and server are legitimate and can communicate securely.

3.  **Digital Signatures & Data Integrity** – SSL also **digitally signs** the data, preventing any unauthorized modifications before it reaches the recipient.

This encryption mechanism is why **HTTPS is much safer than HTTP**. Without encryption, data is transmitted in plain text, making it vulnerable to cybercriminals who can intercept and steal information.

### Why is SSL/TLS Important?
Before SSL was introduced, data sent over the internet was unprotected. If a user entered a credit card number on a shopping website, it could be intercepted by hackers.

SSL solved this problem by **encrypting the data**, making it unreadable to attackers. It also helps:
-   **Protect user privacy**
-   **Prevent phishing attacks** (fraudulent websites pretending to be real ones)
-   **Ensure data integrity** (prevent data manipulation during transmission)

Modern web browsers **no longer support SSL** due to security vulnerabilities. Instead, they use **TLS**, which is an improved and more secure version.

### Are SSL and TLS the Same?
No, but they are closely related.
-   SSL **was** the standard but was deprecated after version 3.0 (1996) due to vulnerabilities.
-   TLS (introduced in 1999) is the modern, secure alternative.

Although SSL is outdated, people still use the term "SSL" when referring to TLS because of its widespread recognition.

### What is an SSL Certificate?
For a website to use SSL/TLS, it must have an **SSL certificate**. This certificate acts like an **ID card**, proving that the website is genuine.

An SSL certificate contains:
-   The **public key** (used for encryption)
-   The **website’s identity**
-   The **Certificate Authority (CA) that issued it**

When a user visits a website, their browser checks the SSL certificate to verify its authenticity.

### Types of SSL Certificates
SSL certificates come in different types, depending on the level of security needed.
1.  **By Coverage:**
    -   **Single-Domain SSL** – Secures one website (e.g., `www.example.com`).
    -   **Wildcard SSL** – Covers a website and all its subdomains (`blog.example.com`, `store.example.com`).
    -   **Multi-Domain SSL** – Protects multiple different websites under one certificate.

2.  **By Validation Level:**
    -   **Domain Validation (DV)** – Basic, cheapest, only verifies domain ownership.
    -   **Organization Validation (OV)** – Confirms business legitimacy and domain ownership.
    -   **Extended Validation (EV)** – The highest level, requiring thorough company verification.

For example, banks and e-commerce websites typically use **EV SSL certificates** to assure customers that their data is safe.

### How to Get an SSL Certificate?
Many organizations provide SSL certificates, but **Certificate Authorities (CAs)** officially issue them. Some well-known CAs include:
-   **Let’s Encrypt** (Free SSL certificates)
-   **DigiCert**
-   **GlobalSign**
-   **GoDaddy**

Businesses can obtain SSL certificates directly from these authorities or use services like **Cloudflare**, which offers free SSL for websites.

### Is SSL/TLS Handshake Still Needed in HTTP/3?
Yes, **HTTP/3 still requires a TLS handshake** because it still relies on encryption for security. However, the way this handshake works has changed significantly due to HTTP/3 using a new transport protocol called **QUIC** instead of TCP.

#### How is HTTP/3 Different?
1. **Moves from TCP to QUIC**
    -   Traditional **HTTP/1.1 and HTTP/2** run over **TCP**, which requires a **three-way handshake** plus a separate **TLS handshake** before secure communication can begin.
    -   **HTTP/3 uses QUIC**, which combines the transport layer and encryption layer into a **single handshake process**.

2. **TLS 1.3 is Integrated**
    -   HTTP/3 **requires TLS 1.3**, which has a much **faster handshake** than older TLS versions.
    -   **Zero Round-Trip Time Resumption (0-RTT)** allows returning visitors to connect instantly without repeating the handshake.

3. **Faster and More Reliable Connections**
    -   QUIC reduces latency by **eliminating TCP's slow handshake process**.
    -   If a packet is lost, QUIC handles it more efficiently, avoiding the **head-of-line blocking** problem in TCP.

#### How Does the HTTP/3 Handshake Work?
1.  **Client sends an initial request** (including TLS 1.3 handshake and QUIC connection setup in one step).
2.  **Server responds with the encryption keys** and confirms the connection.
3.  **Secure communication begins almost instantly.**

This is much faster than HTTP/2, which required multiple steps before encryption could start.