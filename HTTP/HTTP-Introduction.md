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
