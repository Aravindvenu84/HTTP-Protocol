````markdown
# 🌐 Understanding HTTP Protocol in Detail

HTTP (**HyperText Transfer Protocol**) is the communication protocol used between a **client** (browser, mobile app, API tool) and a **server** on the web.

It works using a **request-response model**:

1. Client sends request  
2. Server processes request  
3. Server returns response  

---

# 📌 a. HTTP Methods

HTTP methods define the action the client wants to perform on a resource.

---

## 🔹 GET

Used to **retrieve data** from the server.

### Use Cases

- Open webpage
- Get product list
- Fetch user profile
- Read blog post

### Example

```http
GET /users/10
````

### Notes

* Does not modify data
* Can be cached
* Safe method

---

## 🔹 POST

Used to **send data** and usually create a new resource.

### Use Cases

* User registration
* Login form
* Create new product
* Submit contact form

### Example

```http
POST /users
```

### Notes

* Data sent in request body
* Changes server state

---

## 🔹 PUT

Used to **replace an existing resource completely**.

### Use Cases

* Update full profile
* Replace product details

### Example

```http
PUT /users/10
```

### Notes

* Full update
* Idempotent

---

## 🔹 DELETE

Used to remove a resource.

### Use Cases

* Delete account
* Remove comment
* Delete product

### Example

```http
DELETE /users/10
```

### Notes

* Usually permanent
* Idempotent

---

## 🔹 PATCH

Used to **partially update** a resource.

### Use Cases

* Change email only
* Update password
* Modify one field

### Example

```http
PATCH /users/10
```

### Notes

* Efficient partial update

---

## 🔹 OPTIONS

Used to ask server what methods are supported.

### Use Cases

* API capability check
* CORS preflight request

### Example

```http
OPTIONS /users
```

### Response Example

```http
Allow: GET, POST, PUT
```

---

## 📊 Methods Summary

| Method  | Purpose               | Safe | Idempotent |
| ------- | --------------------- | ---- | ---------- |
| GET     | Read data             | Yes  | Yes        |
| POST    | Create resource       | No   | No         |
| PUT     | Replace resource      | No   | Yes        |
| PATCH   | Partial update        | No   | Usually    |
| DELETE  | Remove resource       | No   | Yes        |
| OPTIONS | Check allowed methods | Yes  | Yes        |

---

# 📌 b. HTTP Response Status Codes

Status codes show the result of the request.

Example:

```http
HTTP/1.1 200 OK
```

---

## 🔹 1xx Informational

Request received, continue processing.

### Examples

* **100 Continue** → Continue sending request body
* **101 Switching Protocols** → Protocol changed (WebSocket)

---

## 🔹 2xx Success

Request completed successfully.

### Examples

* **200 OK** → Success
* **201 Created** → Resource created
* **204 No Content** → Success with no response body

---

## 🔹 3xx Redirection

Client must take additional action.

### Examples

* **301 Moved Permanently** → URL changed permanently
* **302 Found** → Temporary redirect
* **304 Not Modified** → Use cached version

---

## 🔹 4xx Client Errors

Problem caused by client request.

### Examples

* **400 Bad Request** → Invalid request syntax
* **401 Unauthorized** → Authentication required
* **403 Forbidden** → Access denied
* **404 Not Found** → Resource not found
* **405 Method Not Allowed** → Method unsupported
* **429 Too Many Requests** → Rate limit exceeded

---

## 🔹 5xx Server Errors

Problem on server side.

### Examples

* **500 Internal Server Error** → Generic server issue
* **502 Bad Gateway** → Invalid upstream response
* **503 Service Unavailable** → Maintenance / overloaded
* **504 Gateway Timeout** → Upstream too slow

---

## 📊 Status Code Summary

| Category | Meaning       |
| -------- | ------------- |
| 1xx      | Informational |
| 2xx      | Success       |
| 3xx      | Redirect      |
| 4xx      | Client Error  |
| 5xx      | Server Error  |

---

# 📌 c. HTTP Headers

Headers contain metadata about request or response.

---

# 🔹 Common Request Headers

## Host

Specifies target domain.

```http
Host: example.com
```

---

## User-Agent

Identifies browser or app.

```http
User-Agent: Chrome/146
```

---

## Accept

Formats client can receive.

```http
Accept: application/json
```

---

## Authorization

Used for tokens or credentials.

```http
Authorization: Bearer token123
```

---

## Content-Type

Type of request body.

```http
Content-Type: application/json
```

---

## Cookie

Sends stored cookies.

```http
Cookie: sessionid=abc123
```

---

## Referer

Shows previous page URL.

---

## Origin

Used in CORS requests.

---

# 🔹 Common Response Headers

## Content-Type

Type of returned content.

```http
Content-Type: text/html
```

---

## Content-Length

Size of response body.

---

## Set-Cookie

Stores cookie in browser.

```http
Set-Cookie: sessionid=abc123
```

---

## Cache-Control

Caching instructions.

```http
Cache-Control: max-age=3600
```

---

## Location

Redirect target URL.

```http
Location: /login
```

---

## Server

Shows web server software.

```http
Server: nginx
```

---

## Access-Control-Allow-Origin

Controls cross-origin access.

```http
Access-Control-Allow-Origin: *
```

---

# 📌 Example Full Request

```http
POST /login HTTP/1.1
Host: site.com
Content-Type: application/json

{
  "user":"admin",
  "pass":"123"
}
```

---

# 📌 Example Full Response

```http
HTTP/1.1 200 OK
Content-Type: application/json
Set-Cookie: session=abc

{
  "message":"Login success"
}
```

---

# 🔐 Security Headers Examples

* Strict-Transport-Security
* Content-Security-Policy
* X-Frame-Options
* X-Content-Type-Options

---

# 📌 Final Summary

HTTP is the foundation of web communication.

* **Methods** define action
* **Status codes** define result
* **Headers** define metadata
* **Body** contains actual data

Understanding HTTP is essential for:

* Web Development
* API Testing
* SOC Analysis
* Web Security
* Troubleshooting

---

```
```
````markdown
# 🌐 HTTP Security Headers, CORS & Authentication

This guide explains important HTTP security headers, Cross-Origin Resource Sharing (CORS), and common HTTP authentication methods used in modern web applications.

---

# 📌 a. HTTP Headers for Security

Security headers are HTTP response headers used to protect websites from common attacks such as XSS, clickjacking, downgrade attacks, and insecure content loading.

---

## 🔹 Content-Security-Policy (CSP)

### What It Is

**Content-Security-Policy** controls which resources the browser is allowed to load.

It helps prevent:

- Cross-Site Scripting (XSS)
- Malicious inline scripts
- Unauthorized third-party resources
- Data injection attacks

### Example

```http
Content-Security-Policy: default-src 'self';
````

### Meaning

Only allow content from the same domain.

### More Advanced Example

```http
Content-Security-Policy: default-src 'self'; script-src 'self' cdn.example.com;
```

Allows scripts only from:

* Same domain
* cdn.example.com

### Best Practices

* Use `default-src 'self'`
* Avoid `unsafe-inline`
* Restrict script sources
* Use report-only mode before enforcement

---

## 🔹 X-Frame-Options

### What It Is

Prevents your website from being loaded inside an `<iframe>`.

Helps stop:

* Clickjacking attacks

### Example

```http
X-Frame-Options: DENY
```

### Values

| Value      | Meaning              |
| ---------- | -------------------- |
| DENY       | Never allow framing  |
| SAMEORIGIN | Allow same site only |

### Best Practice

Use:

```http
X-Frame-Options: SAMEORIGIN
```

or use CSP:

```http
Content-Security-Policy: frame-ancestors 'self';
```

---

## 🔹 X-XSS-Protection

### What It Is

Old browser XSS filter header.

### Example

```http
X-XSS-Protection: 1; mode=block
```

### Important Note

Modern browsers largely ignore or deprecated this header.

### Best Practice

Use **CSP** instead of relying on this header.

---

## 🔹 Strict-Transport-Security (HSTS)

### What It Is

Forces browsers to always use HTTPS.

Prevents:

* SSL stripping attacks
* Accidental HTTP usage

### Example

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

### Meaning

Use HTTPS only for 1 year.

### Best Practices

* Enable only after HTTPS works properly
* Use long max-age
* Include subdomains if ready

---

## 📊 Security Headers Summary

| Header           | Purpose                         |
| ---------------- | ------------------------------- |
| CSP              | Prevent XSS / control resources |
| X-Frame-Options  | Prevent clickjacking            |
| X-XSS-Protection | Legacy XSS filter               |
| HSTS             | Force HTTPS                     |

---

# 📌 b. HTTP Access Control & CORS Basics

## What is CORS?

**CORS (Cross-Origin Resource Sharing)** is a browser security mechanism that controls requests made from one origin to another origin.

### Origin Means:

Combination of:

* Protocol
* Domain
* Port

Examples:

```text
https://site.com
https://api.site.com
http://site.com:3000
```

These can be different origins.

---

## Example Scenario

Frontend:

```text
https://app.com
```

API:

```text
https://api.app.com
```

Browser blocks request unless server allows it.

---

# Why CORS Errors Happen

Common causes:

* Missing `Access-Control-Allow-Origin`
* Wrong allowed origin
* Backend not handling OPTIONS request
* Missing allowed headers
* Missing allowed methods
* Credentials used without permission

---

## Example Browser Error

```text
Access to fetch has been blocked by CORS policy
```

---

# How to Fix CORS Errors

## Allow Specific Origin

```http
Access-Control-Allow-Origin: https://app.com
```

---

## Allow Methods

```http
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
```

---

## Allow Headers

```http
Access-Control-Allow-Headers: Content-Type, Authorization
```

---

## Allow Credentials

```http
Access-Control-Allow-Credentials: true
```

### Important Rule

If credentials are enabled:

```http
Access-Control-Allow-Origin: *
```

is not allowed.

Use exact domain.

---

## Handle Preflight Request

Browser may send:

```http
OPTIONS /api/data
```

Server must respond properly.

---

# Common CORS Fixes by Backend

## Node.js Express Example

```javascript
const cors = require("cors");
app.use(cors({
  origin: "https://app.com"
}));
```

---

## Apache Example

```apache
Header set Access-Control-Allow-Origin "https://app.com"
```

---

## Nginx Example

```nginx
add_header Access-Control-Allow-Origin https://app.com;
```

---

# Best Practices for CORS

* Allow only trusted domains
* Avoid `*` for sensitive APIs
* Restrict methods
* Restrict headers
* Use HTTPS
* Validate server-side always

---

# 📌 c. HTTP Authentication Methods

Authentication verifies who the user is.

---

# 🔹 Basic Authentication

## How It Works

Browser sends username and password encoded in Base64.

### Example

```http
Authorization: Basic YWRtaW46MTIzNA==
```

(Base64 of `admin:1234`)

### Pros

* Simple
* Easy for testing

### Risks

* Credentials sent every request
* Base64 is not encryption
* Unsafe without HTTPS

### Best Practice

Use only with HTTPS.

---

# 🔹 Bearer Token Authentication

## How It Works

Client sends token instead of password.

### Example

```http
Authorization: Bearer eyJhbGciOi...
```

Usually:

* JWT token
* OAuth token
* Session access token

### Pros

* No password sent repeatedly
* Better for APIs
* Stateless authentication possible

### Risks

* Token theft if leaked
* Must expire properly

---

# Basic vs Bearer Comparison

| Method | Uses Password Each Request | Good for APIs | Recommended     |
| ------ | -------------------------- | ------------- | --------------- |
| Basic  | Yes                        | Limited       | Only with HTTPS |
| Bearer | No                         | Yes           | Yes             |

---

# Authentication Best Practices

## Use HTTPS Always

Protect credentials and tokens.

---

## Use Short Token Expiry

Reduce stolen token risk.

---

## Store Tokens Securely

Prefer:

* HttpOnly cookies
* Secure storage

Avoid unsafe storage where possible.

---

## Use Refresh Tokens Carefully

Short-lived access token + refresh token model.

---

## Implement Logout / Revocation

Allow tokens to be invalidated.

---

## Use Strong Password Policy

For login systems using passwords.

---

## Rate Limit Login Attempts

Prevent brute force attacks.

---

## Use MFA

Multi-factor authentication adds strong protection.

---

# Example Secure API Request

```http
GET /profile HTTP/1.1
Host: api.site.com
Authorization: Bearer token123
```

---

# Final Summary

## Security Headers

* CSP → Prevent XSS
* X-Frame-Options → Prevent clickjacking
* HSTS → Force HTTPS

## CORS

Browser protection for cross-origin requests.

Fix by configuring:

* Allowed origins
* Methods
* Headers
* Credentials

## Authentication

* Basic = username/password
* Bearer = token-based modern method

Understanding these topics is essential for:

* Web Security
* SOC Analysis
* API Development
* Penetration Testing
* Secure Backend Design

---

```
```

