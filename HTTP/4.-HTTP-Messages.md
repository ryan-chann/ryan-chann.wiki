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