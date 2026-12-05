# Lab 1 Notes: Client-Server Flow and HTTP Inspection

## How the Client and Server Divide the Work

Every page load starts with two programs talking over a network. On my laptop, the web browser acts as the client: it takes a web address, builds an outgoing request, caches responses, and turns received bytes into a visual page. Across the network, a host machine runs server software such as Nginx, Apache, or Express on port `80` for HTTP or port `443` for HTTPS. That server waits for incoming connections, checks the requested path, and sends back either a static file or a generated response along with status metadata.

## End-to-End Request Flow

When I type an address into the browser bar, the exchange moves through six connected stages:

```text
URL Input -> DNS Resolution -> TCP/TLS Socket -> HTTP Request -> Server Response -> DOM Render
```

1. **URL Input:** The browser reads the scheme (`https`), host (`developer.mozilla.org`), and resource path (`/`).
2. **DNS Resolution:** The system asks a DNS resolver to translate the domain name into an IPv4 or IPv6 server address.
3. **TCP/TLS Socket:** The client opens a TCP connection through a three-way handshake and negotiates a TLS session so headers and payloads stay encrypted.
4. **HTTP Request:** The browser writes a `GET` request line together with headers such as `Host`, `User-Agent`, `Accept`, and `Accept-Encoding`.
5. **Server Response:** The server returns a status code (such as `200 OK` or `304 Not Modified`), response headers (`Content-Type`, `Cache-Control`), and the HTML document body.
6. **DOM Render:** As the HTML parser reads `<link>`, `<script>`, and `<img>` tags, the browser fires follow-up requests for styles, scripts, and images before painting the final layout.

## Observing Live Traffic in Chrome DevTools

To watch this process happen in real time, I opened Chrome, pressed `Ctrl + Shift + I` to launch Developer Tools, and switched to the **Network** panel. After ticking **Disable cache** so assets would download fresh rather than from disk, I loaded `https://developer.mozilla.org/en-US/` and filtered the request list by **Doc**.

Clicking the top document entry showed a `GET` request served over `h2` (HTTP/2) with a `200 OK` status. Under **Response Headers**, the server reported `content-type: text/html; charset=utf-8` along with compressed delivery (`content-encoding: br` or `gzip`) and caching rules. Switching to the **Preview** and **Response** tabs revealed the raw HTML sent before the browser built the DOM tree. Finally, the **Timing** waterfall broke down the exact millisecond cost of DNS lookup, initial TCP connection, TLS handshake, Waiting for server response (TTFB), and content download. Checking a plain test endpoint such as `https://httpbin.org/html` confirmed the same request-response cycle without extra sub-resources cluttering the waterfall.
