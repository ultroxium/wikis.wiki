# HTTP Protocol Overview

## What is HTTP?
**HTTP (HyperText Transfer Protocol)** is the foundation of data communication on the web. It's a request-response protocol between clients and servers.

## Basic Flow

```mermaid
sequenceDiagram
    participant Client as Client (Browser)
    participant DNS
    participant Server as Web Server
    
    Client->>DNS: Resolve example.com
    DNS-->>Client: IP: 93.184.216.34
    Client->>Server: HTTP Request
    Note over Server: Process Request
    Server-->>Client: HTTP Response
    Note over Client: Render Content
```

## HTTP Request Structure

```mermaid
graph TD
    A[HTTP Request] --> B[Request Line]
    A --> C[Headers]
    A --> D[Empty Line]
    A --> E[Body - Optional]
    
    B --> B1["GET /api/users HTTP/1.1"]
    C --> C1["Host: example.com<br/>User-Agent: Chrome/91.0<br/>Accept: application/json"]
    E --> E1["{name: 'John', age: 30}"]
```

### Example Request:
```http
GET /products?category=books HTTP/1.1
Host: api.store.com
User-Agent: Mozilla/5.0
Accept: application/json
Authorization: Bearer token123
```

## HTTP Response Structure

```mermaid
graph TD
    A[HTTP Response] --> B[Status Line]
    A --> C[Headers]
    A --> D[Empty Line]
    A --> E[Body]
    
    B --> B1["HTTP/1.1 200 OK"]
    C --> C1["Content-Type: application/json<br/>Content-Length: 348<br/>Cache-Control: max-age=3600"]
    E --> E1["Response Data (HTML, JSON, etc.)"]
```

### Example Response:
```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 52
Set-Cookie: sessionId=abc123

{"id": 1, "name": "JavaScript Book", "price": 29.99}
```

## Common HTTP Methods

```mermaid
graph LR
    A[HTTP Methods] --> B[GET<br/>Retrieve data]
    A --> C[POST<br/>Create resource]
    A --> D[PUT<br/>Update entire resource]
    A --> E[PATCH<br/>Partial update]
    A --> F[DELETE<br/>Remove resource]
    A --> G[HEAD<br/>Headers only]
    A --> H[OPTIONS<br/>Check allowed methods]
```

### Real Examples:
- **GET** `/users/123` - Fetch user with ID 123
- **POST** `/users` - Create new user
- **PUT** `/users/123` - Replace user 123 entirely
- **PATCH** `/users/123` - Update user's email only
- **DELETE** `/users/123` - Delete user 123

## Status Codes

```mermaid
graph TD
    A[Status Codes] --> B[1xx Informational]
    A --> C[2xx Success]
    A --> D[3xx Redirection]
    A --> E[4xx Client Error]
    A --> F[5xx Server Error]
    
    B --> B1[100 Continue]
    C --> C1[200 OK<br/>201 Created<br/>204 No Content]
    D --> D1[301 Moved Permanently<br/>302 Found<br/>304 Not Modified]
    E --> E1[400 Bad Request<br/>401 Unauthorized<br/>404 Not Found]
    F --> F1[500 Internal Server Error<br/>502 Bad Gateway<br/>503 Service Unavailable]
```

## HTTP Headers Categories

```mermaid
mindmap
  root((HTTP Headers))
    General
      Date
      Connection
      Cache-Control
    Request
      Host
      User-Agent
      Accept
      Authorization
      Cookie
    Response
      Server
      Set-Cookie
      Location
      Allow
    Entity
      Content-Type
      Content-Length
      Content-Encoding
      Last-Modified
```

## Connection Lifecycle

```mermaid
stateDiagram-v2
    [*] --> DNS_Lookup
    DNS_Lookup --> TCP_Handshake
    TCP_Handshake --> TLS_Handshake: HTTPS
    TCP_Handshake --> Send_Request: HTTP
    TLS_Handshake --> Send_Request
    Send_Request --> Wait_Response
    Wait_Response --> Process_Response
    Process_Response --> Keep_Alive: Connection: keep-alive
    Process_Response --> Close: Connection: close
    Keep_Alive --> Send_Request: New Request
    Close --> [*]
```

## HTTP vs HTTPS

```mermaid
graph LR
    subgraph HTTP
        A1[Client] -->|Plain Text| B1[Server]
        B1 -->|Plain Text| A1
    end
    
    subgraph HTTPS
        A2[Client] -->|Encrypted| B2[Server]
        B2 -->|Encrypted| A2
    end
    
    style HTTP fill:#ffcccc
    style HTTPS fill:#ccffcc
```

**Key Differences:**
- **HTTP**: Port 80, unencrypted, vulnerable to MITM attacks
- **HTTPS**: Port 443, TLS/SSL encrypted, secure communication

## Request-Response Example Flow

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant Server
    participant Database
    
    User->>Browser: Click "Login"
    Browser->>Browser: Prepare POST request
    Browser->>Server: POST /login<br/>Body: {email, password}
    Server->>Server: Validate credentials
    Server->>Database: Query user
    Database-->>Server: User data
    Server->>Server: Generate session
    Server-->>Browser: 200 OK<br/>Set-Cookie: session=xyz
    Browser->>Browser: Store cookie
    Browser-->>User: Show dashboard
```

## Caching Mechanism

```mermaid
graph TD
    A[Client Request] --> B{Cache Check}
    B -->|Cache Miss| C[Forward to Server]
    B -->|Cache Hit| D{Fresh?}
    D -->|Yes| E[Return Cached]
    D -->|No| F[Validate with Server]
    F -->|304 Not Modified| E
    F -->|200 OK| G[Update Cache]
    C --> G
    G --> H[Return Response]
```

## Common Headers Explained

### Request Headers:
- **Host**: `example.com` - Target server
- **User-Agent**: Browser/client identification
- **Accept**: `text/html,application/json` - Preferred response formats
- **Authorization**: `Bearer token123` - Authentication
- **Cookie**: `sessionId=abc` - Client state

### Response Headers:
- **Content-Type**: `application/json` - Response format
- **Set-Cookie**: `sessionId=xyz` - State to store
- **Cache-Control**: `max-age=3600` - Caching rules
- **Location**: `/new-path` - Redirect destination

## HTTP/2 vs HTTP/1.1

```mermaid
graph TD
    subgraph "HTTP/1.1"
        A1[Request 1] --> B1[Response 1]
        B1 --> A2[Request 2]
        A2 --> B2[Response 2]
    end
    
    subgraph "HTTP/2"
        C1[Request 1] --> D1[Response 1]
        C2[Request 2] --> D2[Response 2]
        C3[Request 3] --> D3[Response 3]
    end
    
    style A1 fill:#ffcccc
    style A2 fill:#ffcccc
    style C1 fill:#ccffcc
    style C2 fill:#ccffcc
    style C3 fill:#ccffcc
```

**HTTP/2 Advantages:**
- Multiplexing (parallel requests)
- Server push
- Header compression
- Binary protocol

## REST API Example

```mermaid
graph LR
    subgraph "RESTful Endpoints"
        A[GET /books] -->|List all books| B[200 + Array]
        C[GET /books/1] -->|Get book #1| D[200 + Object]
        E[POST /books] -->|Create book| F[201 Created]
        G[PUT /books/1] -->|Update book #1| H[200 OK]
        I[DELETE /books/1] -->|Delete book #1| J[204 No Content]
    end
```

## Error Handling Flow

```mermaid
flowchart TD
    A[Client Request] --> B{Valid Request?}
    B -->|No| C[400 Bad Request]
    B -->|Yes| D{Authenticated?}
    D -->|No| E[401 Unauthorized]
    D -->|Yes| F{Authorized?}
    F -->|No| G[403 Forbidden]
    F -->|Yes| H{Resource Exists?}
    H -->|No| I[404 Not Found]
    H -->|Yes| J{Server OK?}
    J -->|No| K[500 Internal Error]
    J -->|Yes| L[200 OK + Response]
```

## Key Concepts Summary

1. **Stateless Protocol**: Each request is independent
2. **Text-based**: Human-readable format (HTTP/1.1)
3. **Request-Response**: Client initiates, server responds
4. **Methods**: Define action type (GET, POST, etc.)
5. **Status Codes**: Indicate result (200, 404, 500, etc.)
6. **Headers**: Metadata about request/response
7. **Body**: Actual data being transferred
8. **Caching**: Reduce server load and latency
9. **Security**: HTTPS adds encryption layer
10. **Versions**: HTTP/1.1 → HTTP/2 → HTTP/3 (QUIC)