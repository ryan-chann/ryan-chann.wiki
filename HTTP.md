**Table of Contents**
- [Introduction](#introduction)
  - [HTTP is Stateless and General-Purpose](#http-is-stateless-and-general-purpose)
  - [HTTP Hides Service Implementation Details](#http-hides-service-implementation-details)
  - [HTTP Supports Intermediaries (Proxies \& Gateways)](#http-supports-intermediaries-proxies--gateways)
  - [HTTP Defines Communication, Not Internal Behavior](#http-defines-communication-not-internal-behavior)
- [History \& Evolution](#history--evolution)
  - [The Birth of HTTP (1990) - HTTP/0.9](#the-birth-of-http-1990---http09)
  - [The Expansion of HTTP (1996) – HTTP/1.0](#the-expansion-of-http-1996--http10)
  - [The Standardization of HTTP (1997, revised in 1999 and 2014) - HTTP/1.1](#the-standardization-of-http-1997-revised-in-1999-and-2014---http11)
  - [The Shift to Performance (2015) – HTTP/2](#the-shift-to-performance-2015--http2)
  - [The Future of HTTP (2022) – HTTP/3](#the-future-of-http-2022--http3)

# Introduction

## HTTP is Stateless and General-Purpose
* HTTP follows a **request-response model**, meaning a client sends a request (e.g., "Give me this webpage"), and the server responds (e.g., "Here it is").
* It is **stateless**, meaning the server does not remember previous requests from the same client. Each request is independent.
* Because HTTP is **application-level**, it doesn’t care about lower-level details like how data is transmitted (that’s the job of TCP/IP).
* It provides a **generic interface** that works with various types of data (e.g., text, images, videos, APIs).

## HTTP Hides Service Implementation Details
* HTTP provides a **uniform interface** for clients (browsers, mobile apps, APIs) to interact with servers.
* Clients don’t need to know how the server is implemented—they only interact with its **public interface (URLs, headers, response codes, etc.)**.
* Similarly, servers don’t need to know why a client is making a request—each request is handled **independently** without assuming a particular use case.

## HTTP Supports Intermediaries (Proxies & Gateways)
* HTTP allows proxies and gateways to sit between the client and the server to modify, cache, or translate requests.
* Example:
  * A caching proxy can store frequently accessed web pages to reduce server load.
  * A gateway can translate requests between HTTP and another protocol (e.g., a legacy database system).

## HTTP Defines Communication, Not Internal Behavior
* HTTP only **defines how messages are structured and interpreted**—it does not dictate how a server internally processes them.
* Servers must ensure that **successful requests** reflect the expected changes (e.g., a "DELETE" request should actually remove a resource).
* However, since multiple clients can interact with a server simultaneously, **changes might not be immediately visible to all clients.**
</br>

# History & Evolution
## The Birth of HTTP (1990) - HTTP/0.9
The **first version of HTTP**, introduced by **Tim Berners-Lee** at CERN, was a **very simple protocol**:

* It supported **only one method**: `GET` (to request a hypertext document).
* There were **no headers**–just a request and a response with the document's content.
* It was **connectionless**: after sending the response, the connection was closed.
* It was **designed for hypertext only** (HTML documents), making it extremely limited.

At this stage, the web was in its infancy, used mainly for sharing simple documents.

## The Expansion of HTTP (1996) – HTTP/1.0
As the Web **grew beyond simple text documents**, HTTP needed to evolve. HTTP/1.0 introduced **several improvements**:
* **Full request and response headers** (allowing metadata like content type, language, and caching instructions).
* **Support for different media types** (not just HTML but images, videos, etc.).
* **Status codes** (e.g., 200 OK, 404 Not Found, etc.) to describe responses.
* **Proxies and caching** to reduce load on servers.

However, HTTP/1.0 still had a major limitation: **each request required a new TCP connection**, which caused inefficiencies.

## The Standardization of HTTP (1997, revised in 1999 and 2014) - HTTP/1.1
HTTP/1.1 **built on HTTP/1.0 but made major improvements** to **efficiency, reliability, and flexibility**:
* **Persistent Connections (Keep-Alive by Default)** – Instead of closing the connection after each request, multiple requests could use the same TCP connection, reducing latency.
* **Chunked Transfer Encoding** – Allowed sending data in parts (useful for dynamic content like streaming).
* **Content Negotiation** – Clients and servers could now negotiate which data formats (HTML, JSON, XML, etc.) to use.
* **Caching and Conditional Requests** – Better cache control mechanisms to reduce unnecessary data transfers.
* **Range Requests** – Clients could request only part of a resource (useful for video streaming and resuming downloads).

HTTP/1.1 became the **longest-lasting and most widely adopted version** of HTTP, remaining dominant for nearly two decades.

## The Shift to Performance (2015) – HTTP/2
With the rise of **rich web applications**, HTTP/1.1's request-response model became a bottleneck. HTTP/2 was introduced to **significantly improve speed and efficiency**.

* **Multiplexing** – Multiple requests could be sent **simultaneously over a single connection** (instead of one at a time).
* **Header Compression (HPACK)** – Reduced the size of headers, saving bandwidth.
* **Server Push** – Allowed the server to proactively send resources to the client before they are requested.
* **Binary Protocol** – Unlike text-based HTTP/1.1, HTTP/2 used **binary frames**, making it more efficient to parse and transmit data.

HTTP/2 was a game-changer for performance but still relied on **TCP**, which has inherent latency issues.

## The Future of HTTP (2022) – HTTP/3
To further optimize web performance, **HTTP/3** was introduced with a major transport shift:

* **Moves from TCP to QUIC (over UDP)** – QUIC, developed by Google, significantly reduces connection setup time and packet loss issues.

* **Faster and More Reliable** – QUIC supports **multiplexing** without the **head-of-line blocking** issue that affected HTTP/2 over TCP.

* **Built-in Security** – HTTP/3 is encrypted **by default** using TLS 1.3, improving security.

HTTP/3 is still being adopted, but it represents the **future of web communication**, making sites faster and more resilient.