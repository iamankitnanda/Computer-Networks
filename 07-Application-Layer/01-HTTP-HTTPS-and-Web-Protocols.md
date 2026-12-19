
# 🌐 HTTP, HTTPS and Web Protocols

## 1. What is HTTP?

HTTP stands for **Hypertext Transfer Protocol**.

It is an application-layer protocol used for communication between a web browser (client) and a web server.

In simple words:

HTTP defines how a browser requests information from a server and how the server responds.

### 🌍 Real-Life Example

Imagine visiting a restaurant.

1. You (client) ask the waiter for food.
2. The waiter (HTTP request) carries your order.
3. The kitchen (server) prepares the food.
4. The waiter brings your food (HTTP response).

Similarly, a browser requests a webpage, and the server sends the required content.

```mermaid
sequenceDiagram
    participant C as 💻 Client / Browser
    participant S as 🌐 Web Server

    C->>S: HTTP Request
    Note over S: Processes the request
    S-->>C: HTTP Response
    Note over C: Displays webpage
```

---

## 2. How Does HTTP Work?

HTTP follows a **Request-Response Model**.

There are two main participants:

- **Client:** The device or application requesting information.
- **Server:** The system that provides the requested information.

### Step-by-Step Working

Suppose you open:

`https://example.com`

1. The browser identifies the server using DNS.
2. It establishes the required network connection.
3. The browser sends an HTTP request.
4. The server processes the request.
5. The server sends an HTTP response.
6. The browser displays the received content.

```mermaid
flowchart TD
    A["👤 User enters website"] --> B["🌐 Browser"]
    B --> C["🔍 DNS Resolution"]
    C --> D["🔗 Connect to Server"]
    D --> E["📨 HTTP Request"]
    E --> F["🖥️ Web Server"]
    F --> G["📦 HTTP Response"]
    G --> H["🌐 Browser displays webpage"]

    style B fill:#219EBC,color:#fff
    style E fill:#7B2CBF,color:#fff
    style F fill:#F4A261,color:#000
    style G fill:#2A9D8F,color:#fff
```

---

## 3. HTTP Request

An HTTP Request is a message sent by a client to a server asking for a resource or requesting an action.

For example:

- Opening a webpage.
- Submitting a login form.
- Requesting user details.
- Uploading a file.

### Main Parts of an HTTP Request

An HTTP request generally contains:

1. Request Line
2. Headers
3. Blank Line
4. Optional Body

### Example HTTP Request

```http
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Chrome
Accept: text/html
```

Let's understand it:

| Part | Meaning |
|---|---|
| GET | HTTP Method |
| /index.html | Requested resource |
| HTTP/1.1 | HTTP version |
| Host | Website domain |
| User-Agent | Identifies the client software |
| Accept | Indicates acceptable response formats |

---

## 4. HTTP Methods

HTTP methods describe what action the client wants the server to perform.

Important HTTP methods:

### 🟢 GET

Used to retrieve data from a server.

**Example:** Opening a webpage or requesting a user's profile.

### 🔵 POST

Used to submit data to a server, often to create a resource or perform an action.

**Example:** Submitting a registration form.

### 🟠 PUT

Used to create or completely replace the state of a resource at a specified URI.

**Example:** Replacing a user's profile information.

### 🟣 PATCH

Used to partially update an existing resource.

**Example:** Updating only a user's profile picture.

### 🔴 DELETE

Used to request deletion of a resource.

**Example:** Deleting a user account.

### Comparison Table

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | View profile |
| POST | Submit/create data | Register account |
| PUT | Replace resource | Replace full profile |
| PATCH | Partially update | Change username |
| DELETE | Delete resource | Remove a post |

**Important:** GET is intended for retrieving data and should not be used for actions that change server state.

---

## 5. HTTP Response

After receiving a request, the server sends an HTTP Response.

An HTTP response generally contains:

1. Status Line
2. Headers
3. Blank Line
4. Optional Body

### Example HTTP Response

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 120

<html>
<body>
    <h1>Welcome!</h1>
</body>
</html>
```

Explanation:

| Part | Meaning |
|---|---|
| HTTP/1.1 | HTTP version |
| 200 | Status code |
| OK | Status description |
| Content-Type | Type of returned content |
| Content-Length | Size of response body in bytes |
| HTML | Actual webpage content |

---

## 6. HTTP Status Codes

Status codes tell the client what happened when the server processed a request.

They are divided into five categories.

```mermaid
flowchart TD
    A["HTTP Status Codes"] --> B["1xx Informational"]
    A --> C["2xx Success"]
    A --> D["3xx Redirection"]
    A --> E["4xx Client Error"]
    A --> F["5xx Server Error"]

    B --> G["Request processing information"]
    C --> H["Request successful"]
    D --> I["Further action / redirect"]
    E --> J["Problem with client request"]
    F --> K["Server failed to process request"]

    style B fill:#219EBC,color:#fff
    style C fill:#2A9D8F,color:#fff
    style D fill:#E9C46A,color:#000
    style E fill:#E76F51,color:#fff
    style F fill:#7B2CBF,color:#fff
```

### Important Status Codes

| Code | Meaning | Explanation |
|---|---|---|
| 200 | OK | Request successful |
| 201 | Created | Resource successfully created |
| 204 | No Content | Successful request with no response body |
| 301 | Moved Permanently | Resource has a permanent new URL |
| 302 | Found | Temporary redirection |
| 304 | Not Modified | Cached resource can be reused |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication is required or failed |
| 403 | Forbidden | Server refuses access |
| 404 | Not Found | Requested resource not found |
| 500 | Internal Server Error | Server encountered an error |
| 502 | Bad Gateway | Gateway received an invalid response |
| 503 | Service Unavailable | Server temporarily unavailable |

### Easy Memory Trick

- 2xx = Success
- 3xx = Redirect
- 4xx = Client-side problem
- 5xx = Server-side problem

---

## 7. What is HTTPS?

HTTPS stands for **Hypertext Transfer Protocol Secure**.

It is the secure version of HTTP.

HTTPS uses **TLS (Transport Layer Security)** to protect communication between the browser and server.

It provides three important security properties:

1. **Confidentiality:** Helps prevent outsiders from reading transmitted data.
2. **Integrity:** Helps detect unauthorized changes to transmitted data.
3. **Authentication:** Helps verify the server's identity through digital certificates.

### HTTP vs HTTPS

```mermaid
flowchart TD
    A["Browser"] --> B["HTTP"]
    A --> C["HTTPS"]

    B --> D["HTTP Communication<br/>No built-in TLS protection"]
    C --> E["TLS Protection<br/>Encryption + Integrity + Authentication"]

    style B fill:#E76F51,color:#fff
    style C fill:#2A9D8F,color:#fff
    style E fill:#7B2CBF,color:#fff
```

| HTTP | HTTPS |
|---|---|
| Uses HTTP | Uses HTTP over TLS |
| No built-in encryption | Protects communication using TLS |
| No TLS-based server authentication | Uses certificates for server authentication |
| Default port 80 | Default port 443 |
| Less suitable for sensitive communication | Used for secure web communication |

**Example:**

When you log in to a website using HTTPS, TLS helps protect your login information while it travels between your browser and the server.

---

## 8. What is a Digital Certificate?

A digital certificate is an electronic document used to prove the identity of a website or server.

It is generally issued by a trusted Certificate Authority (CA).

When you visit an HTTPS website:

1. The server presents its digital certificate.
2. The browser checks whether it is trusted and valid.
3. The browser verifies that it matches the website.
4. TLS establishes protected communication.

```mermaid
sequenceDiagram
    participant B as 💻 Browser
    participant S as 🌐 Server
    participant CA as 🏢 Certificate Authority

    B->>S: Request secure connection
    S-->>B: Sends digital certificate
    B->>B: Checks certificate validity and trust
    Note over B,S: TLS handshake establishes secure keys
    B->>S: Encrypted HTTP communication
```

**Remember:** A certificate helps authenticate a server. It is not itself the encryption process.

---

## 9. HTTP Versions

HTTP has evolved to improve performance and communication.

| Version | Important Feature |
|---|---|
| HTTP/1.0 | Basic request-response communication |
| HTTP/1.1 | Persistent connections and improved connection handling |
| HTTP/2 | Binary framing, multiplexing and header compression |
| HTTP/3 | Uses QUIC over UDP instead of TCP |

### HTTP/1.1 vs HTTP/2 vs HTTP/3

- **HTTP/1.1:** Uses text-based messages and commonly uses persistent TCP connections.
- **HTTP/2:** Uses binary framing and allows multiple streams over one connection.
- **HTTP/3:** Uses QUIC, which runs over UDP and provides features such as secure transport and independent streams.

---

## 10. Common HTTP Headers

Headers provide additional information about requests and responses.

| Header | Purpose |
|---|---|
| Host | Identifies the target host |
| User-Agent | Identifies client software |
| Accept | Indicates acceptable response types |
| Content-Type | Describes the body format |
| Content-Length | Indicates body size |
| Authorization | Carries authentication credentials or tokens |
| Cookie | Sends stored cookies |
| Set-Cookie | Instructs the browser to store a cookie |
| Cache-Control | Controls caching behavior |

---

## 11. Cookies and Sessions

### What is a Cookie?

A cookie is a small piece of data stored by a browser for a website.

It can help websites remember information such as preferences or session identifiers.

### What is a Session?

A session represents a period of interaction between a user and an application.

A server may maintain session information and use a session identifier to associate requests with that information.

### How Cookies and Sessions Work

```mermaid
sequenceDiagram
    participant U as 👤 User
    participant B as 🌐 Browser
    participant S as 🖥️ Server

    U->>B: Login
    B->>S: Send login request
    S-->>B: Login successful + session cookie
    B->>B: Store cookie
    B->>S: Send next request with cookie
    S->>S: Identify session
    S-->>B: Return requested data
```

**Important Difference:**

- Cookie: Stored on the client/browser.
- Session data: Commonly stored on the server.

---

## 12. Real-Life Example: Opening a Website

Let's combine everything.

Suppose Ankit opens a website and logs in.

1. DNS resolves the domain name.
2. The browser establishes a connection with the server.
3. TLS protects the HTTPS connection.
4. The browser sends an HTTP GET request.
5. The server responds with a status code and webpage.
6. The browser displays the webpage.
7. Ankit submits a login form using an HTTP POST request.
8. The server verifies the login and may create a session.
9. A session cookie helps the browser identify that session in later requests.

```mermaid
flowchart TD
    A["🌐 Enter Website URL"] --> B["DNS Resolution"]
    B --> C["🔐 Establish HTTPS Connection"]
    C --> D["📨 HTTP GET Request"]
    D --> E["🖥️ Server Response"]
    E --> F["📄 Display Website"]
    F --> G["👤 Submit Login Form"]
    G --> H["📨 HTTP POST Request"]
    H --> I["🔍 Server Verifies Login"]
    I --> J["🍪 Session Cookie"]
    J --> K["✅ Logged In"]

    style C fill:#7B2CBF,color:#fff
    style E fill:#219EBC,color:#fff
    style K fill:#2A9D8F,color:#fff
```

---

## 13. Quick Revision

| Concept | Meaning |
|---|---|
| HTTP | Protocol for web communication |
| HTTPS | HTTP protected using TLS |
| Request | Message sent by client |
| Response | Message returned by server |
| GET | Retrieve data |
| POST | Submit data |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Request resource deletion |
| Status Code | Indicates request result |
| TLS | Protects communication |
| Digital Certificate | Helps verify server identity |
| Cookie | Small data stored by browser |
| Session | Represents user interaction state |

### 🧠 Remember It Easily

Think of HTTP as a conversation:

- Request → Asking a question.
- Server → Processing the question.
- Response → Giving an answer.
- Status Code → Telling whether the request succeeded.
- HTTPS → Protecting the conversation.

**One-line Definition:**

HTTP is an application-layer protocol that enables communication between web clients and servers through requests and responses, while HTTPS protects this communication using TLS.
