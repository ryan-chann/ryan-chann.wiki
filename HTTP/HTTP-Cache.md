HTTP caching is a mechanism that stores copies of responses to improve the speed and efficiency of future requests. When a client requests a resource, the cached version can be reused instead of making a new request to the origin server. This reduces latency, minimizes bandwidth usage, and decreases the server load.

**Table of Contents**
- [Why is Caching Important?](#why-is-caching-important)
- [Types of HTTP Caches](#types-of-http-caches)
  - [1. Private Cache](#1-private-cache)
  - [2. Shared Caches](#2-shared-caches)
    - [2.1. Proxy Caches](#21-proxy-caches)
    - [2.2. Managed Caches](#22-managed-caches)
- [Heuristic Caching](#heuristic-caching)
  - [What is Heuristic Caching?](#what-is-heuristic-caching)
  - [Example of Heuristic Caching](#example-of-heuristic-caching)
  - [Why is Heuristic Caching Important?](#why-is-heuristic-caching-important)
  - [How to Prevent Heuristic Caching?](#how-to-prevent-heuristic-caching)
- [Fresh and Stale HTTP Cache Based on Age and Expiry](#fresh-and-stale-http-cache-based-on-age-and-expiry)
  - [Fresh vs. Stale Cache](#fresh-vs-stale-cache)
  - [How Age Determines Cache Freshness](#how-age-determines-cache-freshness)
  - [How `Age` is Communicated in Shared Caches](#how-age-is-communicated-in-shared-caches)
  - [`Expires` vs `max-age`: Which One to Use?](#expires-vs-max-age-which-one-to-use)
    - [1. `Expires` (Used in HTTP/1.0 – Absolute Expiry Date)](#1-expires-used-in-http10--absolute-expiry-date)
    - [2. `max-age` (Preferred in HTTP/1.1 – Relative Expiry)](#2-max-age-preferred-in-http11--relative-expiry)

## Why is Caching Important?
1. **Improved Performance** – Cached responses reduce latency, meaning faster page loads.
2. **Reduced Server Load** – Fewer requests reach the origin server, reducing database queries and processing.
3. **Lower Bandwidth Usage** – Clients retrieve data from a cache instead of downloading the same content repeatedly.

## Types of HTTP Caches
![Type of HTTP Caches](https://github.com/ryan-chann/ryan-chann/blob/main/assets/img/type-of-cache.svg)
In HTTP caching, there are two main types of caches: **private caches** and **shared caches**. These caches improve performance by storing responses and reusing them for future requests, reducing the load on the origin server and improving response times.

### 1. Private Cache
A **private cache** is specific to an individual user or device, typically found in **web browsers**. When a browser caches a page or resource, it does so for a single user, ensuring that personalized content (such as user-specific dashboards, messages, or settings) is stored **only** for that user.

**Why is Private Caching Important?**
* Prevents **unintentional information leakage**—other users can't access your personalized content.
* Improves **performance**—by storing responses locally, reducing server load.
* Ensures **privacy**—since it's only accessible to the user who requested it.

**How to Enforce Private Caching?**
To explicitly indicate that a response should only be stored in a private cache, use the `Cache-Control` header with the `private` directive:
```
Cache-Control: private
```
> **Note**: Just because a response has a cookie doesn’t mean it’s private. A server should explicitly specify `private` in caching rules if needed.

### 2. Shared Caches
A **shared cache** sits between the client and server, allowing multiple users to benefit from cached responses. This improves **efficiency** by reducing redundant requests to the origin server. Shared caches come in two forms:

#### 2.1. Proxy Caches
* These are used by **network proxies** to reduce external traffic.
* They store responses and serve them to multiple users within a network.
* Developers don’t manage these directly, so HTTP headers must control their behavior.

**Challenges with Proxy Caches**
Older proxy caches sometimes don’t fully support modern caching standards, causing issues. To mitigate this, developers often use **kitchen-sink headers** like:
```
Cache-Control: no-store, no-cache, max-age=0, must-revalidate, proxy-revalidate
```
> **Modern Solutions**: With the rise of **HTTPS encryption**, most proxy caches can no longer intercept and cache responses. However, in controlled enterprise environments (e.g., corporate networks), proxy caches can still function if the organization installs special certificates.

#### 2.2. Managed Caches
These are explicitly deployed and controlled by service developers. Examples include:
* **CDNs (Content Delivery Networks)** – like Cloudflare, Akamai, or Fastly.
* **Reverse Proxies** – such as Nginx and Varnish.
* **Service Workers** – caching mechanisms built into web applications.

**Why Use Managed Caches?**
* They reduce **server load** by handling repeated requests efficiently.
* They provide **better control** over cache expiration and invalidation.
* They allow **custom caching strategies** beyond the standard HTTP caching rules.

**Example of a Managed Cache Rule**
A developer might override the standard HTTP cache behavior using:
```
Cache-Control: no-store
```
However, managed caches (like Varnish or service workers) can still store the response using their own logic. This doesn’t mean they’re violating HTTP caching rules—it just means the system has its own caching logic.
> **CDN-Specific Headers**: Some CDNs use custom headers like `Surrogate-Control`, and there’s ongoing work to standardize a `CDN-Cache-Control` header.

## Heuristic Caching
HTTP was designed to **cache as much as possible** to improve performance and reduce unnecessary requests to the server. Even if a response does **not** include explicit caching directives (`Cache-Control` or `Expires`), some responses can still be **stored and reused** based on heuristic caching.

### What is Heuristic Caching?
Heuristic caching is a method where a client (like a browser) **guesses how long to store and reuse a cached response** when no explicit caching policy is provided.

It works by analyzing existing metadata in the response, such as:
* `Last-Modified` – The date the resource was last changed.
* `Date` – The date when the response was sent.

If no `Cache-Control` or `Expires` header is present, **the client assumes the content is still valid** based on a heuristic rule.

### Example of Heuristic Caching
Consider this HTTP response from a server:
```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1024
Date: Tue, 22 Feb 2022 22:22:22 GMT
Last-Modified: Tue, 22 Feb 2021 22:22:22 GMT

<!doctype html>
<html>
...
```
* The **response does NOT include** a `Cache-Control` or `Expires` header.
* The `Last-Modified` date indicates the content **hasn’t changed in a year**.
* The client assumes the content **is still fresh** and decides to cache it.

**How Long Will It Be Cached?**

The HTTP specification **recommends caching it for 10% of its age** at the time of storage.
* If the content was **last modified 1 year ago**, the cache might keep it for **0.1 years (~36.5 days)** before revalidating.
* After this time, the client may send a **conditional request** to check if the content has changed.

### Why is Heuristic Caching Important?
* It **reduces unnecessary server requests**, improving load times.
* It was useful **before** `Cache-Control` **became widely adopted**.
* It still applies to **older web pages** or poorly configured servers.

### How to Prevent Heuristic Caching?
To ensure caching behavior is **fully controlled**, always include **explicit cache headers**, like:
* To prevent caching entirely:
    ```
    Cache-Control: no-store
    ```
* To set an exact expiration time:
    ```
    Cache-Control: max-age=86400  # (Caches for 1 day)
    ```
* To force revalidation before reuse:
    ```
    Cache-Control: must-revalidate
    ```
## Fresh and Stale HTTP Cache Based on Age and Expiry
### Fresh vs. Stale Cache
In HTTP caching, stored responses have two states:
* Fresh: The cache is still valid and can be used directly.
* Stale: The cache has expired and needs to be revalidated with the origin server.

The key factor that determines freshness is **age**.

### How Age Determines Cache Freshness
* **Age** in HTTP caching refers to **the time elapsed since the response was generated** by the server.
* Similar to TTL (Time-To-Live) in other caching mechanisms.
* Defined in HTTP headers to control how long content can be served from the cache.

**Example HTTP Response with** `max-age`
```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1024
Date: Tue, 22 Feb 2022 22:22:22 GMT
Cache-Control: max-age=604800  # 7 days (604800 seconds)
```

**How Freshness Works in This Case:**
* The response is **fresh** for **7 days** from `22 Feb 2022, 22:22:22 GMT`.
* After 7 days, it becomes **stale** and requires revalidation.

### How `Age` is Communicated in Shared Caches
When a **shared cache** (like a CDN) serves a cached response, it includes an `Age` header to indicate how long it has been stored.

**Example: A Cached Response Stored for 1 Day**
```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1024
Date: Tue, 22 Feb 2022 22:22:22 GMT
Cache-Control: max-age=604800  # Cache for 7 days
Age: 86400  # 1 day (86400 seconds) has passed
```
**Client's View of the Freshness:**
* `max-age` is **604800 seconds** (7 days).
* `Age` is **86400 seconds** (1 day).
* Remaining fresh time = **604800 - 86400 = 518400 seconds** (6 days).

The client **does not need to request the server again** until the remaining time expires.

### `Expires` vs `max-age`: Which One to Use?
#### 1. `Expires` (Used in HTTP/1.0 – Absolute Expiry Date)
* Specifies a fixed date and time when the cache expires.
* Example:
```
Expires: Tue, 28 Feb 2022 22:22:22 GMT
```
* **Problems with `Expires`**:
  * Parsing date formats is difficult.
  * System clock manipulation can cause issues.
  * Bugs in some implementations.

#### 2. `max-age` (Preferred in HTTP/1.1 – Relative Expiry)
* Defines freshness using **elapsed time** instead of an absolute date.
```
Cache-Control: max-age=604800  # Cache for 7 days
```
* **Advantages of** `max-age`:
  * Easier to implement.
  * Avoids clock synchronization issues.
  * Takes precedence if both `Expires` and `max-age` are present.
