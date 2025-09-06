# Proxy Complete Guide

## What is a Proxy?
A **proxy server** acts as an intermediary between clients and servers, forwarding requests and responses while potentially adding functionality like caching, filtering, or anonymization.

## How Proxy Works

```mermaid
sequenceDiagram
    participant Client
    participant Proxy
    participant Internet
    participant Target Server
    
    Client->>Proxy: Request to website.com
    Proxy->>Proxy: Log/Filter/Modify
    Proxy->>Internet: Forward Request
    Internet->>Target Server: Request
    Target Server-->>Internet: Response
    Internet-->>Proxy: Response
    Proxy->>Proxy: Cache/Filter/Modify
    Proxy-->>Client: Final Response
```

## Types of Proxies

```mermaid
graph TD
    A[Proxy Types] --> B["Forward Proxy"]
    A --> C["Reverse Proxy"]
    A --> D["Transparent Proxy"]
    A --> E["Anonymous Proxy"]
    A --> F["Elite Proxy"]
    A --> G["SOCKS Proxy"]
    A --> H["HTTP/HTTPS Proxy"]
    A --> I["Residential Proxy"]
    A --> J["Datacenter Proxy"]
    
    B --> B1["Client-side<br/>Hides client IP"]
    C --> C1["Server-side<br/>Load balancing"]
    D --> D1["No client config<br/>ISP level"]
    E --> E1["Hides IP<br/>Shows proxy usage"]
    F --> F1["Complete anonymity<br/>No proxy headers"]
```

## Forward Proxy vs Reverse Proxy

```mermaid
graph LR
    subgraph "Forward Proxy"
        C1[Client 1] --> FP[Forward<br/>Proxy]
        C2[Client 2] --> FP
        C3[Client 3] --> FP
        FP --> I1[Internet]
        I1 --> W1[Website A]
        I1 --> W2[Website B]
    end
    
    subgraph "Reverse Proxy"
        U1[User 1] --> I2[Internet]
        U2[User 2] --> I2
        I2 --> RP[Reverse<br/>Proxy]
        RP --> S1[Server 1]
        RP --> S2[Server 2]
        RP --> S3[Server 3]
    end
    
    style FP fill:#ffcc00
    style RP fill:#00ccff
```

## Proxy Headers

```mermaid
graph TD
    A[Proxy Headers] --> B[X-Forwarded-For]
    A --> C[X-Forwarded-Host]
    A --> D[X-Forwarded-Proto]
    A --> E[X-Real-IP]
    A --> F[Via]
    A --> G[Forwarded]
    
    B --> B1["Client's original IP<br/>X-Forwarded-For: 203.0.113.7"]
    C --> C1["Original host<br/>X-Forwarded-Host: example.com"]
    D --> D1["Original protocol<br/>X-Forwarded-Proto: https"]
    E --> E1["Real client IP<br/>X-Real-IP: 203.0.113.7"]
    F --> F1["Proxy chain<br/>Via: 1.1 proxy.example.com"]
    G --> G1["RFC 7239 standard<br/>Forwarded: for=192.0.2.60;proto=http"]
```

## HTTP Proxy Flow

```mermaid
sequenceDiagram
    participant Client
    participant HTTP Proxy
    participant Target
    
    Note over Client: HTTP Proxy
    Client->>HTTP Proxy: GET http://example.com/page
    HTTP Proxy->>Target: GET /page<br/>Host: example.com
    Target-->>HTTP Proxy: 200 OK<br/>HTML Content
    HTTP Proxy-->>Client: 200 OK<br/>HTML Content
    
    Note over Client: HTTPS via CONNECT
    Client->>HTTP Proxy: CONNECT example.com:443
    HTTP Proxy-->>Client: 200 Connection Established
    Client->>HTTP Proxy: TLS Handshake (encrypted)
    HTTP Proxy->>Target: TLS Handshake (tunneled)
    Note over Client,Target: Encrypted tunnel established
```

## SOCKS Proxy

```mermaid
graph TD
    subgraph "SOCKS Protocol Versions"
        A[SOCKS4] --> A1[TCP only<br/>No authentication<br/>IPv4 only]
        B[SOCKS4a] --> B1[TCP only<br/>DNS through proxy<br/>IPv4 only]
        C[SOCKS5] --> C1[TCP & UDP<br/>Authentication<br/>IPv4 & IPv6<br/>DNS resolution]
    end
    
    subgraph "SOCKS5 Flow"
        D[Client] --> E[Authentication]
        E --> F[Connection Request]
        F --> G[Proxy Connects]
        G --> H[Data Transfer]
    end
```

### SOCKS5 Connection Example:
```
1. Client → Proxy: Authentication
   [0x05][0x01][0x00]  # Version 5, 1 method, no auth

2. Proxy → Client: Method Selection
   [0x05][0x00]  # Version 5, no auth required

3. Client → Proxy: Connection Request
   [0x05][0x01][0x00][0x03][0x0A]example.com[0x00][0x50]
   # Connect, reserved, IPv4, domain (10 chars), port 80

4. Proxy → Client: Connection Reply
   [0x05][0x00][0x00][0x01][IP][PORT]
   # Success, reserved, IPv4, bind address
```

## Reverse Proxy Use Cases

```mermaid
mindmap
  root((Reverse Proxy))
    Load Balancing
      Round Robin
      Least Connections
      IP Hash
      Weighted
    SSL Termination
      Decrypt at proxy
      Internal HTTP
      Certificate management
    Caching
      Static content
      API responses
      Reduce backend load
    Security
      Hide backend servers
      DDoS protection
      WAF integration
    Compression
      Gzip/Brotli
      Reduce bandwidth
    Request Routing
      Path-based
      Header-based
      Geographic
```

## Load Balancing Algorithms

```mermaid
graph TD
    subgraph "Round Robin"
        RR[Proxy] --> RR1[Server 1]
        RR --> RR2[Server 2]
        RR --> RR3[Server 3]
        RR -.->|1,4,7| RR1
        RR -.->|2,5,8| RR2
        RR -.->|3,6,9| RR3
    end
    
    subgraph "Least Connections"
        LC[Proxy] --> LC1[Server 1<br/>5 connections]
        LC --> LC2[Server 2<br/>3 connections]
        LC --> LC3[Server 3<br/>7 connections]
        LC ==>|Next| LC2
    end
    
    subgraph "IP Hash"
        IH[Proxy] --> IH1[Server 1]
        IH --> IH2[Server 2]
        IH --> IH3[Server 3]
        IH -.->|IP: 192.x.x.x| IH1
        IH -.->|IP: 10.x.x.x| IH2
    end
```

## Nginx Reverse Proxy Configuration

```nginx
# Basic Reverse Proxy
server {
    listen 80;
    server_name example.com;
    
    location / {
        proxy_pass http://backend_servers;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# Load Balancing
upstream backend_servers {
    least_conn;  # or ip_hash, random
    server backend1.example.com:8080 weight=3;
    server backend2.example.com:8080 weight=2;
    server backend3.example.com:8080 backup;
}

# Caching
proxy_cache_path /cache levels=1:2 keys_zone=my_cache:10m max_size=1g;
server {
    location / {
        proxy_cache my_cache;
        proxy_cache_valid 200 302 10m;
        proxy_cache_valid 404 1m;
        proxy_pass http://backend;
    }
}
```

## HAProxy Configuration Example

```
global
    maxconn 4096
    
defaults
    mode http
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms
    
frontend web_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/cert.pem
    
    # ACL Rules
    acl is_api path_beg /api
    acl is_static path_end .jpg .png .css .js
    
    # Routing
    use_backend api_servers if is_api
    use_backend static_servers if is_static
    default_backend web_servers
    
backend web_servers
    balance roundrobin
    option httpchk GET /health
    server web1 10.0.1.1:8080 check
    server web2 10.0.1.2:8080 check
    
backend api_servers
    balance leastconn
    server api1 10.0.2.1:3000 check
    server api2 10.0.2.2:3000 check
```

## Proxy Authentication

```mermaid
sequenceDiagram
    participant Client
    participant Proxy
    participant Server
    
    Client->>Proxy: Request without auth
    Proxy-->>Client: 407 Proxy Authentication Required<br/>Proxy-Authenticate: Basic
    Client->>Client: Generate credentials
    Client->>Proxy: Request with<br/>Proxy-Authorization: Basic dXNlcjpwYXNz
    Proxy->>Proxy: Validate credentials
    Proxy->>Server: Forward request
    Server-->>Proxy: Response
    Proxy-->>Client: Response
```

## Transparent Proxy

```mermaid
graph TD
    subgraph "Network Level Interception"
        A[Client Device] --> B[Router/Gateway]
        B --> C[Transparent Proxy]
        C --> D[Internet]
        
        B -.->|iptables redirect| C
        C -.->|No client config needed| D
    end
    
    subgraph "Use Cases"
        E[Content Filtering]
        F[Bandwidth Management]
        G[Corporate Monitoring]
        H[ISP Caching]
    end
```

### IPTables Transparent Proxy Setup:
```bash
# Redirect HTTP traffic to proxy
iptables -t nat -A PREROUTING -p tcp --dport 80 \
  -j REDIRECT --to-port 3128

# Redirect HTTPS traffic
iptables -t nat -A PREROUTING -p tcp --dport 443 \
  -j REDIRECT --to-port 3129
```

## Proxy Chaining

```mermaid
graph LR
    C[Client] --> P1[Proxy 1<br/>Company]
    P1 --> P2[Proxy 2<br/>ISP]
    P2 --> P3[Proxy 3<br/>VPN]
    P3 --> I[Internet]
    I --> S[Target Server]
    
    style P1 fill:#ffcccc
    style P2 fill:#ccffcc
    style P3 fill:#ccccff
```

## Proxy Performance Metrics

```mermaid
graph TD
    A[Metrics] --> B[Latency]
    A --> C[Throughput]
    A --> D[Cache Hit Rate]
    A --> E[Connection Pool]
    
    B --> B1[Request processing time<br/>Network round trip<br/>SSL handshake]
    C --> C1[Requests/second<br/>Bandwidth usage<br/>Concurrent connections]
    D --> D1[Cache hits / Total requests<br/>Bandwidth saved<br/>Response time improvement]
    E --> E1[Active connections<br/>Idle connections<br/>Connection reuse rate]
```

## Security Considerations

```mermaid
mindmap
  root((Proxy Security))
    Authentication
      Basic Auth
      Digest Auth
      NTLM
      Kerberos
      Client Certificates
    Encryption
      SSL/TLS
      End-to-end
      Certificate validation
    Access Control
      IP Whitelisting
      User ACLs
      Domain filtering
    Logging
      Access logs
      Error logs
      Audit trail
    Threats
      Man-in-the-middle
      DNS poisoning
      SSL stripping
      Proxy bypass
```

## CDN as Reverse Proxy

```mermaid
graph TD
    subgraph "Global CDN Network"
        U1[User US] --> E1[Edge US]
        U2[User EU] --> E2[Edge EU]
        U3[User Asia] --> E3[Edge Asia]
        
        E1 --> O[Origin Server]
        E2 --> O
        E3 --> O
        
        E1 -.->|Cache| C1[Cache Storage]
        E2 -.->|Cache| C2[Cache Storage]
        E3 -.->|Cache| C3[Cache Storage]
    end
```

## Proxy Bypass Techniques

```mermaid
flowchart TD
    A[Proxy Bypass Methods] --> B[Direct Connection]
    A --> C[VPN Tunnel]
    A --> D[SSH Tunnel]
    A --> E[Web-based Proxy]
    A --> F[DNS Tunneling]
    
    B --> B1[PAC file exceptions<br/>Whitelist IPs]
    C --> C1[Encrypted tunnel<br/>Different port]
    D --> D1[SSH -D dynamic port<br/>SOCKS proxy]
    E --> E1[HTTPS proxy sites<br/>Translation services]
    F --> F1[DNS queries as data<br/>Port 53 usually open]
```

## Proxy Auto-Configuration (PAC)

```javascript
// PAC File Example
function FindProxyForURL(url, host) {
    // Direct connection for local addresses
    if (isInNet(host, "10.0.0.0", "255.0.0.0") ||
        isInNet(host, "172.16.0.0", "255.240.0.0") ||
        isInNet(host, "192.168.0.0", "255.255.0.0")) {
        return "DIRECT";
    }
    
    // Use different proxies for different domains
    if (dnsDomainIs(host, ".example.com")) {
        return "PROXY proxy.example.com:8080";
    }
    
    // Load balance between proxies
    if (Math.random() < 0.5) {
        return "PROXY proxy1.company.com:3128";
    } else {
        return "PROXY proxy2.company.com:3128";
    }
}
```

## Squid Proxy Configuration

```
# Basic Squid Configuration
http_port 3128

# Access Control Lists
acl localnet src 192.168.0.0/16
acl SSL_ports port 443
acl Safe_ports port 80 21 443
acl CONNECT method CONNECT

# Access Rules
http_access deny !Safe_ports
http_access deny CONNECT !SSL_ports
http_access allow localnet
http_access deny all

# Caching
cache_dir ufs /var/cache/squid 10000 16 256
cache_mem 256 MB
maximum_object_size 50 MB

# Logging
access_log /var/log/squid/access.log
cache_log /var/log/squid/cache.log
```

## API Gateway as Reverse Proxy

```mermaid
graph LR
    subgraph "API Gateway Functions"
        A[API Gateway] --> B[Authentication]
        A --> C[Rate Limiting]
        A --> D[Request Routing]
        A --> E[Response Transform]
        A --> F[Monitoring]
        A --> G[Caching]
    end
    
    subgraph "Backend Services"
        D --> S1[User Service]
        D --> S2[Order Service]
        D --> S3[Payment Service]
    end
    
    Client --> A
```

## Proxy Troubleshooting

```mermaid
flowchart TD
    A[Connection Issue] --> B{Direct Connection Works?}
    B -->|Yes| C{Proxy Settings Correct?}
    B -->|No| D[Network Issue]
    
    C -->|Yes| E{Authentication Required?}
    C -->|No| F[Fix Proxy Configuration]
    
    E -->|Yes| G{Credentials Valid?}
    E -->|No| H[Check Proxy Logs]
    
    G -->|Yes| I[Check Firewall/ACL]
    G -->|No| J[Update Credentials]
    
    H --> K[Check Status Code]
    K --> L[407: Auth Required<br/>502: Bad Gateway<br/>503: Service Unavailable<br/>504: Gateway Timeout]
```

## Common Proxy Ports

```mermaid
graph TD
    A[Standard Ports] --> B[HTTP Proxy: 8080, 3128, 8888]
    A --> C[HTTPS Proxy: 8443, 3129]
    A --> D[SOCKS4/5: 1080, 1081]
    A --> E[Squid: 3128]
    A --> F[Privoxy: 8118]
    A --> G[TinyProxy: 8888]
    A --> H[Transparent: 80, 443]
```

## Best Practices

✅ **Security**
- Always use HTTPS for sensitive data
- Implement strong authentication
- Regular security audits
- Monitor proxy logs

✅ **Performance**
- Enable caching where appropriate
- Use connection pooling
- Implement load balancing
- Monitor response times

✅ **Configuration**
- Document proxy settings
- Use PAC files for complex rules
- Implement failover proxies
- Regular backup of configurations

✅ **Monitoring**
- Track cache hit rates
- Monitor bandwidth usage
- Alert on failures
- Log analysis