**Table of Contents**
- [1. Introduction](#1-introduction)
  - [1.1. HTTP is Stateless and General-Purpose](#11-http-is-stateless-and-general-purpose)
  - [1.2. HTTP Hides Service Implementation Details](#12-http-hides-service-implementation-details)
  - [1.3. HTTP Supports Intermediaries (Proxies \& Gateways)](#13-http-supports-intermediaries-proxies--gateways)
  - [1.4. HTTP Defines Communication, Not Internal Behavior](#14-http-defines-communication-not-internal-behavior)
- [2. History \& Evolution](#2-history--evolution)
  - [2.1. The Birth of HTTP (1990) - HTTP/0.9](#21-the-birth-of-http-1990---http09)
  - [2.2. The Expansion of HTTP (1996) – HTTP/1.0](#22-the-expansion-of-http-1996--http10)
  - [2.3. The Standardization of HTTP (1997, revised in 1999 and 2014) - HTTP/1.1](#23-the-standardization-of-http-1997-revised-in-1999-and-2014---http11)
  - [2.4. The Shift to Performance (2015) – HTTP/2](#24-the-shift-to-performance-2015--http2)
  - [2.5. The Future of HTTP (2022) – HTTP/3](#25-the-future-of-http-2022--http3)
- [3. HTTP Semantics](#3-http-semantics)
  - [3.1. The Uniform Interface: How HTTP Works](#31-the-uniform-interface-how-http-works)
  - [3.2. HTTP Messages: Requests and Responses](#32-http-messages-requests-and-responses)
    - [(A) Request Messages (Client to Server)](#a-request-messages-client-to-server)
    - [(B) Response Messages (Server to Client)](#b-response-messages-server-to-client)
  - [3.3. HTTP Semantics Components](#33-http-semantics-components)
- [4. HTTP Messages](#4-http-messages)
  - [4.1. Understanding HTTP Request Targets](#41-understanding-http-request-targets)
    - [1. Origin Form(Most Common)](#1-origin-formmost-common)
    - [2. Absolute Form (Used with Proxies)](#2-absolute-form-used-with-proxies)
    - [3. Authority Form (Used with CONNECT for Tunnels)](#3-authority-form-used-with-connect-for-tunnels)
    - [4. Asterisk Form (Used with OPTIONS for Server-Wide Requests)](#4-asterisk-form-used-with-options-for-server-wide-requests)
  - [4.2. Pseudo-Headers](#42-pseudo-headers)
    - [What Are Pseudo-Headers?](#what-are-pseudo-headers)
    - [Pseudo-Headers in Requests](#pseudo-headers-in-requests)
    - [Pseudo-Headers in Responses](#pseudo-headers-in-responses)
- [Connection Management](#connection-management)
  - [Short-Lived Connections (HTTP/1.0)](#short-lived-connections-http10)
  - [Persistent Connections (HTTP/1.1)](#persistent-connections-http11)
  - [HTTP Pipelining (HTTP/1.1)](#http-pipelining-http11)
  - [Hop-by-Hop vs End-to-End](#hop-by-hop-vs-end-to-end)

# 1. Introduction

## 1.1. HTTP is Stateless and General-Purpose
* HTTP follows a **request-response model**, meaning a client sends a request (e.g., "Give me this webpage"), and the server responds (e.g., "Here it is").

* It is **stateless**, meaning the server does not remember previous requests from the same client. Each request is independent.

* Because HTTP is **application-level**, it doesn’t care about lower-level details like how data is transmitted (that’s the job of TCP/IP).

* It provides a **generic interface** that works with various types of data (e.g., text, images, videos, APIs).

## 1.2. HTTP Hides Service Implementation Details
* HTTP provides a **uniform interface** for clients (browsers, mobile apps, APIs) to interact with servers.

* Clients don’t need to know how the server is implemented—they only interact with its **public interface (URLs, headers, response codes, etc.)**.

* Similarly, servers don’t need to know why a client is making a request—each request is handled **independently** without assuming a particular use case.

## 1.3. HTTP Supports Intermediaries (Proxies & Gateways)
* HTTP allows proxies and gateways to sit between the client and the server to modify, cache, or translate requests.

* Example:
  * A caching proxy can store frequently accessed web pages to reduce server load.
  * A gateway can translate requests between HTTP and another protocol (e.g., a legacy database system).

## 1.4. HTTP Defines Communication, Not Internal Behavior
* HTTP only **defines how messages are structured and interpreted**—it does not dictate how a server internally processes them.

* Servers must ensure that **successful requests** reflect the expected changes (e.g., a "DELETE" request should actually remove a resource).

* However, since multiple clients can interact with a server simultaneously, **changes might not be immediately visible to all clients.**


# 2. History & Evolution
## 2.1. The Birth of HTTP (1990) - HTTP/0.9
The **first version of HTTP**, introduced by **Tim Berners-Lee** at CERN, was a **very simple protocol**:

* It supported **only one method**: `GET` (to request a hypertext document).

* There were **no headers**–just a request and a response with the document's content.

* It was **connectionless**: after sending the response, the connection was closed.

* It was **designed for hypertext only** (HTML documents), making it extremely limited.

At this stage, the web was in its infancy, used mainly for sharing simple documents.

## 2.2. The Expansion of HTTP (1996) – HTTP/1.0
As the Web **grew beyond simple text documents**, HTTP needed to evolve. HTTP/1.0 introduced **several improvements**:
* **Full request and response headers** (allowing metadata like content type, language, and caching instructions).

* **Support for different media types** (not just HTML but images, videos, etc.).

* **Status codes** (e.g., 200 OK, 404 Not Found, etc.) to describe responses.

* **Proxies and caching** to reduce load on servers.

However, HTTP/1.0 still had a major limitation: **each request required a new TCP connection**, which caused inefficiencies.

## 2.3. The Standardization of HTTP (1997, revised in 1999 and 2014) - HTTP/1.1
HTTP/1.1 **built on HTTP/1.0 but made major improvements** to **efficiency, reliability, and flexibility**:
* **Persistent Connections (Keep-Alive by Default)** – Instead of closing the connection after each request, multiple requests could use the same TCP connection, reducing latency.

* **Chunked Transfer Encoding** – Allowed sending data in parts (useful for dynamic content like streaming).

* **Content Negotiation** – Clients and servers could now negotiate which data formats (HTML, JSON, XML, etc.) to use.

* **Caching and Conditional Requests** – Better cache control mechanisms to reduce unnecessary data transfers.

* **Range Requests** – Clients could request only part of a resource (useful for video streaming and resuming downloads).

HTTP/1.1 became the **longest-lasting and most widely adopted version** of HTTP, remaining dominant for nearly two decades.

## 2.4. The Shift to Performance (2015) – HTTP/2
With the rise of **rich web applications**, HTTP/1.1's request-response model became a bottleneck. HTTP/2 was introduced to **significantly improve speed and efficiency**.

* **Multiplexing** – Multiple requests could be sent **simultaneously over a single connection** (instead of one at a time).

* **Header Compression (HPACK)** – Reduced the size of headers, saving bandwidth.

* **Server Push** – Allowed the server to proactively send resources to the client before they are requested.

* **Binary Protocol** – Unlike text-based HTTP/1.1, HTTP/2 used **binary frames**, making it more efficient to parse and transmit data.

HTTP/2 was a game-changer for performance but still relied on **TCP**, which has inherent latency issues.

## 2.5. The Future of HTTP (2022) – HTTP/3
To further optimize web performance, **HTTP/3** was introduced with a major transport shift:

* **Moves from TCP to QUIC (over UDP)** – QUIC, developed by Google, significantly reduces connection setup time and packet loss issues.

* **Faster and More Reliable** – QUIC supports **multiplexing** without the **head-of-line blocking** issue that affected HTTP/2 over TCP.

* **Built-in Security** – HTTP/3 is encrypted **by default** using TLS 1.3, improving security.

HTTP/3 is still being adopted, but it represents the **future of web communication**, making sites faster and more resilient.

# 3. HTTP Semantics
When working with HTTP, it's essential to understand its **semantics**–which refers to the meaning behind how HTTP messages are constructed, interpreted, and processed. HTTP semantics define how clients and servers interact with resources, ensuring a **uniform and predictable** way to transfer and manipulate data over the web.

## 3.1. The Uniform Interface: How HTTP Works
HTTP provides a **consistent way** to interact with **any type of resource**, regardless of its implementation or data format. This is achieved by sending **messages** that either **transfer** or **manipulate** representations of a resource.

* A **client** (e.g., browser, API consumer) sends a **request** specifying its intention.
* A **server** (e.g., a web server, API provider) **receives, interprets, and processes** the request.
* The server sends a **response** indicating whether the request was successful, along with the requested data or an error message.
* The **client examines the response** to determine what to do next.

## 3.2. HTTP Messages: Requests and Responses
### (A) Request Messages (Client to Server)
A request message consists of:
1. **A request line** – Specifies the HTTP method (`GET`, `POST`, etc.), the target resource (URL), and the HTTP version.
2. **Headers** – Provide metadata like content type, authentication, and caching instructions.
3. **Optional body** – Contains data for methods like `POST` and `PUT`.

### (B) Response Messages (Server to Client)
A response message consists of:
1. **A status line** – Includes an **HTTP status code** (`200 OK`, `404 Not Found`, etc.).
2. **Headers** – Provide additional metadata like content type, caching info, and cookies.
3. **Optional body** – Contains the requested resource (HTML, JSON, an image, etc.).

**Example Request (GET request for a webpage)**
```
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0
Accept: text/html
```

**Example Response (Successful HTML page retrieval)**
```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1256

<html>
   <body>Welcome to Example.com!</body>
</html>
```

## 3.3. HTTP Semantics Components
HTTP semantics **define what each message means** and how it should be processed.
1. **Request Methods: Indicating Intentions**
Each **HTTP method** represents a different action a client wants to perform on a resource:
   * `GET` → Retrieve data (read-only, no modification).
   * `POST` → Submit data to be processed (e.g., form submission).
   * `PUT` → Replace or update an existing resource.
   * `DELETE` → Remove a resource.
   * `PATCH` → Partially modify an existing resource.
These methods **define the client's intention**, and the server must handle them accordingly.

2. **Status Codes: Understanding Server Responses**
When a server responds, it includes an **HTTP status code** that describes the outcome of the request.
   * 1xx (Informational) – Processing or connection-related messages.
   * 2xx (Success) – Request was successful (`200 OK`, `201 Created`).
   * 3xx (Redirection) – Resource has moved (`301 Moved Permanently`, `302 Found`).
   * 4xx (Client Errors) – Client made a mistake (`400 Bad Request`, `404 Not Found`).
   * 5xx (Server Errors) – Server failed to process request (`500 Internal Server Error`).

3. **Headers: Extending HTTP Semantics**
Headers provide additional **control data and metadata** about requests and responses. Examples:
   * **Request headers**:
     * `Accept: application/json` → Client wants JSON data.
     * `Authorization: Bearer token` → Authentication token.
     * `Content-Type: application/x-www-form-urlencoded` → Specifies request body format.
   * **Response headers**:
     * `Content-Type: text/html` → Response contains an HTML document.
     * `Cache-Control: no-cache` → Browser should not cache the response.
     * `Set-Cookie: sessionId=abc123` → Sends a cookie to the client.

4. **Content Negotiation: Choosing the Best Representation**
A resource may have **multiple representations** (e.g., HTML, JSON, XML), and content negotiation allows the **client and server to agree** on the best format.

   * The client can request a specific format using the `Accept` header:
   ```
   Accept: application/json
   ```
   * The server **chooses the best match** and sends it in the response:
   ```
   Content-Type: application/json
   ```
This is useful for **APIs** that support multiple formats.

# 4. HTTP Messages

## 4.1. Understanding HTTP Request Targets
When a client sends an HTTP request, it must specify** what resource** it wants to access. This is done using the **request target**, which tells the server which page, API, or resource the client is requesting.

There are **four types of request targets** in HTTP, each serving a different purpose:
### 1. Origin Form(Most Common)
   * **What is it?**
     * The request target is an **absolute path** (the part of the URL after the domain).
     * It can include a **query string** (e.g., `?key=value`).
     * The **Host header** provides the domain name.

   * **When is it used?**
     * Used with `GET`, `POST`, `HEAD`, and `OPTIONS` requests.

  **Example Request in Origin Form:**
  ```
  GET /en-US/docs/Web/HTTP/Messages HTTP/1.1
  Host: developer.mozilla.org
  ```
  Here, the server **combines** the path `/en-US/docs/Web/HTTP/Messages` with the `Host: developer.mozilla.org` to determine the full request.

### 2. Absolute Form (Used with Proxies)
  * **What is it?**
     * The request target is a **full URL**, including the scheme (`https://`), domain, and path.
     * The Host header **is not needed** because the target already includes the domain.

   * **When is it used?**
     * Only when **connecting through a proxy** (e.g., when using a browser with a proxy server).
     * Typically used with the `GET` method.

  **Example Request in Absolute Form:**
  ```
  GET https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages HTTP/1.1
  ```
  This is how a proxy server knows where to forward the request.

### 3. Authority Form (Used with CONNECT for Tunnels)
  * **What is it?**
     * The request target consists **only of the domain and port** (no path, no scheme).

   * **When is it used?**
     * Only with the **CONNECT method**, which is used to set up an **HTTP tunnel** for encrypted communication (such as HTTPS through a proxy).

  **Example Request in Authority Form:**
  ```
  CONNECT developer.mozilla.org:443 HTTP/1.1
  ```
  This tells the proxy to create a secure tunnel to `developer.mozilla.org` on port **443** (HTTPS).

### 4. Asterisk Form (Used with OPTIONS for Server-Wide Requests)
  * **What is it?**
     * The request target is just `*` (an asterisk).
     * It **does not refer to a specific resource**, but to the **entire server**.

   * **When is it used?**
     * Only with the **`OPTIONS` method**, which is used to ask a server **what methods it supports** or **retrieve general information**.

  **Example Request in Absolute Form:**
  ```
  OPTIONS * HTTP/1.1
  ```
  This asks the server about its supported capabilities **without targeting a specific resource**.

## 4.2. Pseudo-Headers
### What Are Pseudo-Headers?
In `HTTP/1.x`, requests start with a start-line, which contains:
   * The HTTP **method** (e.g., `GET`, `POST`)
   * The **URL path** (e.g., `/index.html`)
   * The **protocol version** (e.g., `HTTP/1.1`)

Example of an `HTTP/1.1` request:
```
GET /index.html HTTP/1.1
Host: example.com
```
In `HTTP/2`, instead of using a start-line, these elements are now represented as special header fields called pseudo-headers, which always start with a colon (:).

### Pseudo-Headers in Requests
HTTP/2 **requests** use the following pseudo-headers:
<table>
  <tr>
    <th><b>Pseudo-Header</b></th>
    <th><b>Purpose</b></th>
    <th><b>Example</b></th>
  </tr>

  <tr>
    <td><code>:method</code></td>
    <td>The HTTP method</td>
    <td><code>:method: GET</code></td>
  </tr>

  <tr>
    <td><code>:scheme</code></td>
    <td>The protocol (HTTP/HTTPS)</td>
    <td><code>:scheme: https</code></td>
  </tr>

  <tr>
    <td><code>:authority</code></td>
    <td>The domain and port (like <code>Host</code> in HTTP/1.1)</td>
    <td><code>:authority: www.example.com</code></td>
  </tr>

  <tr>
    <td><code>:path</code></td>
    <td>The URL path and query parameters</td>
    <td><code>:path: /index.html?query=1</code></td>
  </tr>
</table>

**Example HTTP/2 Request (Readable Form)**
```
:method: GET
:path: /
:scheme: https
:authority: www.example.com
accept: */*
accept-encoding: gzip, deflate
user-agent: nghttp2/1.61.0
```
**This is functionally the same as an HTTP/1.1 request**, but now formatted as headers instead of a separate request line.

### Pseudo-Headers in Responses
For **HTTP/2 responses**, there is only **one pseudo-header**:
<table>
  <tr>
    <th><b>Pseudo-Header</b></th>
    <th><b>Purpose</b></th>
    <th><b>Example</b></th>
  </tr>

  <tr>
    <td><code>:status</code></td>
    <td>The response status code</td>
    <td><code>:status: 200</code></td>
  </tr>
</table>

**Example HTTP/2 Response (Readable Form)**
```
:status: 200
content-encoding: gzip
age: 112721
cache-control: max-age=604800
content-type: text/html; charset=UTF-8
date: Fri, 13 Sep 2024 12:56:07 GMT
etag: "3147526947+gzip"
```

Just like in HTTP/1.1, this tells the client **the response was successful** (`200 OK`) and includes metadata like caching rules, encoding, and content type.

# Connection Management
![HTTP 1 Connection](https://github.com/ryan-chann/ryan-chann/blob/main/assets/img/http1-connection.png)

## Short-Lived Connections (HTTP/1.0)
* In the early days of HTTP, each request **opened a new TCP connection** and closed it after receiving the response.

* **Problem**: Opening a TCP connection is **slow and resource-intensive** (it requires multiple message exchanges).

* **Impact**: Web pages with multiple elements (images, scripts, styles) required **multiple TCP connections**, increasing **latency** and **network congestion**.

## Persistent Connections (HTTP/1.1)
To solve the problem of frequent connection setups, HTTP/1.1 introduced persistent connections:
  * **A single connection** remains **open for multiple requests**.
  * This significantly **reduces the overhead** of establishing new TCP connections.
  * Controlled using the `Connection: keep-alive` header.

## HTTP Pipelining (HTTP/1.1)
  * **An optimization of persistent connections** where **multiple requests are sent in sequence without waiting for responses**.
  * This further **reduces network latency** by minimizing **round-trip delays**.
  * **Problem**: Pipelining can be inefficient because responses must arrive **in the exact order of requests**, causing **head-of-line (HOL) blocking**.
  * **Result**: Pipelining is rarely used in practice and was **removed in HTTP/2**.

## Hop-by-Hop vs End-to-End
> The difference is not the connection, but rather the type of header used.
  * **Hop-by-Hop**: Features or headers that apply **only to a single connection** between a client and the next node (e.g., a proxy). Each intermediary can modify or remove these headers before forwarding the request.
    * Example: `Connection`, `Keep-Alive`, `Proxy-Authenticate`, `TE`

  * **End-to-End**: Features or headers that must be preserved **all the way** from the client to the origin server. Intermediaries are not allowed to modify these headers unless explicitly permitted.
    * Example: `Cache-control`, `User-Agent`, `Authorization`
