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
