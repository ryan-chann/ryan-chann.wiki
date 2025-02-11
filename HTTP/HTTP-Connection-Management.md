**Table of Contents**
- [Short-Lived Connections (HTTP/1.0)](#short-lived-connections-http10)
- [Persistent Connections (HTTP/1.1)](#persistent-connections-http11)
- [HTTP Pipelining (HTTP/1.1)](#http-pipelining-http11)
- [Hop-by-Hop vs End-to-End](#hop-by-hop-vs-end-to-end)
- [HTTP Stream](#http-stream)
  - [How Do Streams Work in HTTP/2 and HTTP/3?](#how-do-streams-work-in-http2-and-http3)
  - [Streams in QUIC (HTTP/3)](#streams-in-quic-http3)
  - [Real-World Example of Streams](#real-world-example-of-streams)
- [HTTP Multiplexing (HTTP/2)](#http-multiplexing-http2)
- [Server Push (HTTP/2)](#server-push-http2)
  - [How HTTP/2 Server Push Works](#how-http2-server-push-works)
  - [Real-World Example with `curl`](#real-world-example-with-curl)
  - [Benefits of HTTP/2 Server Push](#benefits-of-http2-server-push)
  - [When to Use (and NOT to Use) Server Push](#when-to-use-and-not-to-use-server-push)
  - [How to Implement Server Push](#how-to-implement-server-push)
- [QUIC – Quick UDP Internet Connections (HTTP/3)](#quic--quick-udp-internet-connections-http3)
  - [How Does QUIC Work?](#how-does-quic-work)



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

## HTTP Stream
A **stream** is an independent sequence of data that is sent over a network connection. Think of a stream as a separate lane on a highway where data can travel **independently** of other streams.

In traditional **HTTP/1.1**, each request had to be completed before another one could start. But in **HTTP/2 and HTTP/3**, multiple streams can be sent at the same time over a **single connection**, improving speed and efficiency.

### How Do Streams Work in HTTP/2 and HTTP/3?
1. **Multiple Streams in One Connection**
   * Instead of opening a new connection for each request, streams allow multiple requests and responses to travel in parallel over the **same connection**.

2. **Bidirectional Communication**
   * Streams can be **unidirectional** (data flows in one direction) or **bidirectional** (data flows both ways, like in real-time applications).

3. **Independent Processing**
   * Since streams are independent, if one is delayed, others continue without waiting. This **prevents head-of-line blocking**, which was a big issue in older versions of HTTP.

### Streams in QUIC (HTTP/3)
Since HTTP/3 runs on QUIC, it takes streaming a step further: Streams open **instantly** without waiting for handshakes.
   * **No Head-of-Line Blocking** – If one stream fails, others continue unaffected.
   * **Faster Data Transfer** – More efficient resource loading for webpages.

### Real-World Example of Streams
Imagine you're watching a YouTube video while also reading comments.
   * The video is coming from **one stream**.
   * The comments are loading from **another stream**.
   * If the comments take longer to load, the video **keeps playing smoothly** because the streams are independent.

## HTTP Multiplexing (HTTP/2)
Multiplexing works as the same as pipelining, but it features an algorithm that avoids HOL blocking (*Only Application Layer*).

HTTP/2 **Multiplexing** works:
  * Multiple requests are **sent in parallel**.
  * Responses can arrive **out of order**.
  * No blocking–**new requests** can be sent anytime

Example Breakdown:
  * **Monday**: You send **3 emails** to Person A.
  * **Tuesday**: You receive a reply for **only 1 email**, while the other 2 are still being processed.
  * **Tuesday**: Even though you haven't received all replies yet, you **can still send more emails** without waiting.

Imagine if Person A (the server) **forced** you to wait for all 3 replies before sending new emails. That would be **pipelining**, and it would slow you down if one response took too long.

## Server Push (HTTP/2)
Without Server Push (HTTP/1.1):
  1. You (the browser) request a webpage (HTML) from a server.
  2. The server responds with the HTML page.
  3. Your browser reads the HTML and **only then** realizes it also needs **CSS, JavaScript, images**, etc.
  4. It **requests these additional resources one by one**, leading to delays (latency).
  5. The page loads **slowly** because it's waiting for each request-response cycle.

This **sequential loading** slows down websites, especially for users on slow networks or mobile devices. HTTP/2 Server Push **solves this problem** by allowing the server to **send resources to the browser BEFORE it even asks for them**!

  * Imagine you're at a restaurant. With HTTP/1.1, you order a burger 🍔, the waiter brings it, and **only then** you realize you also need fries 🍟 and a drink 🥤—so you order them separately.

  * With HTTP/2 Server Push, the waiter (server) **already knows** you’ll want fries and a drink, so they **bring them all at once**—saving you time!

### How HTTP/2 Server Push Works
Let's break it down step by step:
  1. The browser requests **index.html** from the server.
  2. The server **analyzes the request** and realizes the browser will also need **style.css, script.js, and logo.png.**
  3. Instead of waiting for the browser to request those files, the server **automatically "pushes" them** along with the HTML response.
  4. The browser **receives everything at once**, reducing the number of round-trips.
  5. The page loads **MUCH faster!**

### Real-World Example with `curl`
```
curl -k -v --http2 https://example.com
```
When the server **pushes resources**, you'll see lines like:
```
Received PUSH_PROMISE for: /style.css
Received PUSH_PROMISE for: /script.js
```
This means the server **preemptively** sent these files **before** the browser even asked!

### Benefits of HTTP/2 Server Push
Pros:
  * **Faster Page Loads**: Gets all necessary files immediately instead of waiting for multiple request cycles
  * **Reduced Latency**: Fewer round trips between the client and server improve loading times.
  * **Better User Experience**: Websites feel more responsive and snappy, especially on slow networks
  * **Optimized Network Usage**: Fewer requests mean less congestion and better bandwidth management.

### When to Use (and NOT to Use) Server Push
While Server Push is powerful, it’s not always beneficial.

✅ Best for:
  * First-time visitors (no cached files).
  * Critical assets like CSS, JS, fonts that are always required.

❌ Avoid if:
  * The user might already have the files cached (pushing redundant files wastes bandwidth).
  * You’re overloading the connection by pushing too many unnecessary files.

### How to Implement Server Push
Most modern servers and CDNs **support Server Push**. If you're using **Apache, Nginx, or a CDN (Cloudflare, Akamai, Fastly)**, you can configure it with the `Link` header:
```
Link: </style.css>; rel=preload; as=style
Link: </script.js>; rel=preload; as=script
```
This tells the browser **what to expect**, improving efficiency.

## QUIC – Quick UDP Internet Connections (HTTP/3)
![HTTP v1 v2 v3 stacks](https://github.com/ryan-chann/ryan-chann/blob/main/assets/img/http-v1-v2-v3-stacks.png)
QUIC is a transport layer protocol developed by Google, designed to **replace TCP** (Transmission Control Protocol) for faster, more secure internet communication. Unlike TCP, which has been the backbone of internet communication for decades, QUIC is built on **UDP (User Datagram Protocol)**, which is traditionally used for things like online gaming and video streaming. However, QUIC enhances UDP with features that make it more reliable for web traffic.

### How Does QUIC Work?
QUIC uses **UDP** instead of TCP but **recreates many of TCP’s features** in a more efficient way and it avoid HOL blocking in the transport layer, unlike HTTP/2 only avoids HOL blocking in the application layer. Let’s go through the key parts:
* **Faster Connection Setup** – QUIC removes TCP’s 3-way handshake and instead uses **0-RTT and 1-RTT handshakes**, meaning data can start flowing almost immediately.

* **Built-in Encryption (TLS 1.3)** – Unlike TCP, which **adds encryption later**, QUIC integrates encryption directly into the protocol, ensuring all data is secure **by default**.

* **Multiplexing & No Head-of-Line Blocking** – QUIC allows **multiple independent streams** of data to be sent at once. If one packet is lost, it **does not** block other packets, unlike TCP.

* **Faster Packet Recovery & Adaptive Congestion Control** – QUIC includes **error correction** and better congestion management, reducing lag and improving data flow on unstable networks.

* **Connection Migration** – QUIC allows users to **switch between networks** (Wi-Fi to 5G, for example) without losing their connection. TCP would normally require a new handshake.
