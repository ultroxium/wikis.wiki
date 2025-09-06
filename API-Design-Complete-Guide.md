# API Design Complete Guide

## What is an API?
**API (Application Programming Interface)** is a contract between different software components that defines how they communicate with each other.

## API Architecture Styles

```mermaid
graph TD
    A[API Architectures] --> B[REST]
    A --> C[GraphQL]
    A --> D[gRPC]
    A --> E[WebSocket]
    A --> F[Webhooks]
    A --> G[SOAP]
    
    B --> B1[Resource-based<br/>HTTP Methods<br/>Stateless]
    C --> C1[Query Language<br/>Single Endpoint<br/>Flexible]
    D --> D1[Binary Protocol<br/>High Performance<br/>Streaming]
    E --> E1[Real-time<br/>Bidirectional<br/>Persistent]
    F --> F1[Event-driven<br/>Push-based<br/>Async]
    G --> G1[XML-based<br/>Enterprise<br/>Strict]
```

## RESTful API Design Principles

```mermaid
mindmap
  root((REST Principles))
    Resources
      Nouns not Verbs
      Collections & Items
      Nested Resources
    HTTP Methods
      GET - Read
      POST - Create
      PUT - Replace
      PATCH - Update
      DELETE - Remove
    Stateless
      No Session State
      Self-contained Requests
    Uniform Interface
      Consistent URLs
      Standard Methods
      HATEOAS
    Representations
      JSON
      XML
      Multiple Formats
    Cacheable
      ETags
      Cache Headers
```

## Resource Naming Conventions

```mermaid
graph LR
    subgraph "Good ✅"
        A1[/users]
        A2[/users/123]
        A3[/users/123/orders]
        A4[/products]
        A5[/shopping-carts]
    end
    
    subgraph "Bad ❌"
        B1[/getUsers]
        B2[/user_list]
        B3[/Users]
        B4[/create-product]
        B5[/shoppingCart]
    end
```

### URL Structure Examples:
```
GET    /api/v1/users           # List users
GET    /api/v1/users/123        # Get user 123
POST   /api/v1/users            # Create user
PUT    /api/v1/users/123        # Replace user 123
PATCH  /api/v1/users/123        # Update user 123
DELETE /api/v1/users/123        # Delete user 123

# Nested Resources
GET    /api/v1/users/123/orders/456
GET    /api/v1/posts/789/comments
```

## API Versioning Strategies

```mermaid
graph TD
    A[API Versioning] --> B[URL Path]
    A --> C[Query Parameter]
    A --> D[Header]
    A --> E[Content Negotiation]
    
    B --> B1["/api/v1/users<br/>/api/v2/users"]
    C --> C1["/api/users?version=1<br/>/api/users?version=2"]
    D --> D1["X-API-Version: 1<br/>X-API-Version: 2"]
    E --> E1["Accept: application/vnd.api+json;version=1<br/>Accept: application/vnd.api+json;version=2"]
```

## Request/Response Design

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Auth
    participant DB
    participant Cache
    
    Client->>API: POST /api/v1/orders
    API->>Auth: Validate Token
    Auth-->>API: Token Valid
    API->>Cache: Check Rate Limit
    Cache-->>API: Within Limits
    API->>API: Validate Request Body
    API->>DB: Create Order
    DB-->>API: Order Created
    API->>Cache: Update Cache
    API-->>Client: 201 Created + Location Header
```

## Authentication & Authorization

```mermaid
graph TD
    subgraph "Authentication Methods"
        A[API Key] --> A1[Simple<br/>Header/Query]
        B[Bearer Token] --> B1[JWT<br/>OAuth 2.0]
        C[Basic Auth] --> C1[Username:Password<br/>Base64 Encoded]
        D[OAuth 2.0] --> D1[Authorization Code<br/>Client Credentials<br/>Implicit<br/>Password]
    end
    
    subgraph "Authorization"
        E[RBAC] --> E1[Role-Based<br/>Access Control]
        F[ABAC] --> F1[Attribute-Based<br/>Access Control]
        G[Scopes] --> G1[read:users<br/>write:orders]
    end
```

### JWT Token Example:
```json
// Header
{
  "alg": "HS256",
  "typ": "JWT"
}

// Payload
{
  "sub": "user123",
  "name": "John Doe",
  "roles": ["admin", "user"],
  "exp": 1719532800
}

// Usage
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

## Error Handling

```mermaid
flowchart TD
    A[Error Response] --> B[Status Code]
    A --> C[Error Body]
    
    B --> B1[4xx Client Errors]
    B --> B2[5xx Server Errors]
    
    C --> D[error_code]
    C --> E[message]
    C --> F[details]
    C --> G[timestamp]
    C --> H[path]
    
    B1 --> I[400 Bad Request<br/>401 Unauthorized<br/>403 Forbidden<br/>404 Not Found<br/>429 Too Many Requests]
    B2 --> J[500 Internal Error<br/>502 Bad Gateway<br/>503 Service Unavailable]
```

### Error Response Format:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request parameters",
    "details": [
      {
        "field": "email",
        "issue": "Invalid email format"
      }
    ],
    "timestamp": "2024-01-15T10:30:00Z",
    "path": "/api/v1/users",
    "request_id": "req_abc123"
  }
}
```

## Pagination Patterns

```mermaid
graph TD
    A[Pagination Types] --> B[Offset/Limit]
    A --> C[Page-Based]
    A --> D[Cursor-Based]
    A --> E[Seek Method]
    
    B --> B1["?offset=20&limit=10"]
    C --> C1["?page=3&size=10"]
    D --> D1["?cursor=eyJpZCI6MTAwfQ"]
    E --> E1["?after_id=100&limit=10"]
```

### Pagination Response:
```json
{
  "data": [...],
  "pagination": {
    "total": 1000,
    "page": 2,
    "per_page": 20,
    "total_pages": 50,
    "links": {
      "first": "/api/users?page=1",
      "prev": "/api/users?page=1",
      "next": "/api/users?page=3",
      "last": "/api/users?page=50"
    }
  }
}
```

## Filtering, Sorting & Search

```mermaid
graph LR
    subgraph "Filtering"
        A1["?status=active"]
        A2["?price[gte]=100&price[lte]=500"]
        A3["?category=electronics,books"]
    end
    
    subgraph "Sorting"
        B1["?sort=created_at"]
        B2["?sort=-price"]
        B3["?sort=category,price"]
    end
    
    subgraph "Search"
        C1["?q=laptop"]
        C2["?search=gaming+mouse"]
        C3["?filter[name][like]=John%"]
    end
```

## Rate Limiting

```mermaid
stateDiagram-v2
    [*] --> Check_Rate
    Check_Rate --> Within_Limit: Count < Limit
    Check_Rate --> Exceeded: Count >= Limit
    
    Within_Limit --> Process_Request
    Process_Request --> Update_Counter
    Update_Counter --> Return_Response
    Return_Response --> [*]
    
    Exceeded --> Return_429
    Return_429 --> [*]
    
    note right of Return_Response
        Headers:
        X-RateLimit-Limit: 100
        X-RateLimit-Remaining: 75
        X-RateLimit-Reset: 1640995200
    end note
    
    note right of Return_429
        Status: 429 Too Many Requests
        Retry-After: 3600
    end note
```

## Caching Strategy

```mermaid
graph TD
    A[Caching Layers] --> B[Browser Cache]
    A --> C[CDN Cache]
    A --> D[API Gateway Cache]
    A --> E[Application Cache]
    A --> F[Database Cache]
    
    B --> B1["Cache-Control<br/>ETag<br/>Last-Modified"]
    C --> C1["Edge Locations<br/>Geographic Distribution"]
    D --> D1["Response Caching<br/>Rate Limiting"]
    E --> E1["Redis/Memcached<br/>In-Memory"]
    F --> F1["Query Cache<br/>Result Sets"]
```

## API Documentation (OpenAPI/Swagger)

```yaml
openapi: 3.0.0
info:
  title: User API
  version: 1.0.0
paths:
  /users/{id}:
    get:
      summary: Get user by ID
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        200:
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        404:
          description: User not found
```

## Webhooks Design

```mermaid
sequenceDiagram
    participant Service
    participant Webhook Registry
    participant Client Endpoint
    participant Retry Queue
    
    Service->>Webhook Registry: Event Occurred
    Webhook Registry->>Webhook Registry: Find Subscribers
    Webhook Registry->>Client Endpoint: POST Event
    alt Success
        Client Endpoint-->>Webhook Registry: 200 OK
        Webhook Registry->>Webhook Registry: Log Success
    else Failure
        Client Endpoint-->>Webhook Registry: 500 Error
        Webhook Registry->>Retry Queue: Add to Retry
        Retry Queue->>Client Endpoint: Retry (Exponential Backoff)
    end
```

### Webhook Payload:
```json
{
  "id": "evt_1234567890",
  "type": "order.created",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "order_id": "ord_abc123",
    "amount": 99.99,
    "customer_id": "cust_xyz789"
  },
  "signature": "sha256=a1b2c3d4..." // HMAC signature
}
```

## GraphQL vs REST

```mermaid
graph TD
    subgraph "REST - Multiple Requests"
        A1[GET /users/123] --> B1[User Data]
        A2[GET /users/123/posts] --> B2[Posts Data]
        A3[GET /users/123/followers] --> B3[Followers Data]
    end
    
    subgraph "GraphQL - Single Request"
        A4[POST /graphql] --> B4[User + Posts + Followers]
    end
```

### GraphQL Query Example:
```graphql
query GetUser {
  user(id: 123) {
    name
    email
    posts(limit: 5) {
      title
      content
    }
    followers {
      count
    }
  }
}
```

## Idempotency

```mermaid
flowchart TD
    A[Request with Idempotency Key] --> B{Key Exists?}
    B -->|No| C[Process Request]
    B -->|Yes| D{Completed?}
    D -->|Yes| E[Return Cached Response]
    D -->|No| F{In Progress?}
    F -->|Yes| G[Wait or Return 409]
    F -->|No| H[Retry Processing]
    C --> I[Store Result]
    I --> J[Return Response]
```

### Idempotent Request:
```http
POST /api/v1/payments
Idempotency-Key: 7b4a8c1d-f3e2-4a5b-9c6d-1e2f3a4b5c6d
Content-Type: application/json

{
  "amount": 100.00,
  "currency": "USD"
}
```

## API Security Best Practices

```mermaid
mindmap
  root((API Security))
    Authentication
      Strong Tokens
      Token Expiration
      Refresh Tokens
    Authorization
      Least Privilege
      Scope-based
      RBAC/ABAC
    Encryption
      HTTPS Only
      Certificate Pinning
      Encrypt Sensitive Data
    Input Validation
      Schema Validation
      SQL Injection Prevention
      XSS Prevention
    Rate Limiting
      Per User
      Per IP
      Adaptive
    Monitoring
      Logging
      Alerting
      Audit Trail
```

## API Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Design
    Design --> Prototype
    Prototype --> Develop
    Develop --> Test
    Test --> Document
    Document --> Deploy
    Deploy --> Monitor
    Monitor --> Maintain
    Maintain --> Deprecate
    Deprecate --> [*]
    
    Monitor --> Iterate: Feedback
    Iterate --> Design: New Version
```

## Performance Optimization

```mermaid
graph TD
    A[Performance] --> B[Response Time]
    A --> C[Throughput]
    A --> D[Scalability]
    
    B --> B1[Caching<br/>CDN<br/>Compression]
    C --> C1[Connection Pooling<br/>Async Processing<br/>Batch Operations]
    D --> D1[Load Balancing<br/>Horizontal Scaling<br/>Microservices]
```

## API Gateway Pattern

```mermaid
graph LR
    subgraph "Clients"
        A[Web App]
        B[Mobile App]
        C[IoT Device]
    end
    
    subgraph "API Gateway"
        D[Gateway]
        D --> E[Auth]
        D --> F[Rate Limit]
        D --> G[Cache]
        D --> H[Transform]
        D --> I[Route]
    end
    
    subgraph "Microservices"
        J[User Service]
        K[Order Service]
        L[Payment Service]
    end
    
    A --> D
    B --> D
    C --> D
    I --> J
    I --> K
    I --> L
```

## Response Format Standards

### Success Response:
```json
{
  "success": true,
  "data": {
    "id": 123,
    "name": "John Doe",
    "email": "john@example.com"
  },
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z",
    "version": "1.0"
  }
}
```

### Collection Response:
```json
{
  "success": true,
  "data": [...],
  "meta": {
    "pagination": {...},
    "filters": {...},
    "sorting": {...}
  },
  "links": {
    "self": "/api/users?page=2",
    "next": "/api/users?page=3"
  }
}
```

## Best Practices Checklist

✅ **Design**
- Use nouns for resources
- Consistent naming conventions
- Proper HTTP methods
- Meaningful status codes

✅ **Security**
- Always use HTTPS
- Implement authentication
- Validate all inputs
- Rate limiting

✅ **Performance**
- Implement caching
- Paginate large datasets
- Use compression
- Optimize queries

✅ **Documentation**
- OpenAPI specification
- Example requests/responses
- Error codes catalog
- Changelog

✅ **Monitoring**
- Request/response logging
- Performance metrics
- Error tracking
- Usage analytics