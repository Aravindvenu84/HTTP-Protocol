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
