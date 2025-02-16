HTTP caching is a mechanism that stores copies of responses to improve the speed and efficiency of future requests. When a client requests a resource, the cached version can be reused instead of making a new request to the origin server. This reduces latency, minimizes bandwidth usage, and decreases the server load.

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
A **shared cache** sits between the client and server, allowing multiple users to benefit from cached responses. This improves **efficiency** by reducing redundant requests to the origin server. **Proxy servers enable shared cache by default but developers can choose to disable or modify the caching techniques.** Shared caches come in two forms:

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