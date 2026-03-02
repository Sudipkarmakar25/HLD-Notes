# How the Internet Works — Request Flow

## Step-by-step Request Flow

## 1. URL Parsing
- Browser parses the URL into scheme, host, path, and query.
- This decides which domain and resource the browser will request next.

## 2. DNS Resolution
- Browser asks a DNS resolver for the domain's IP address.
- The resolver returns an IP (often for a CDN edge), directing the client to the nearest entry point.

## 3. TCP & TLS Connection
- Client and server establish a network connection (TCP or QUIC) and a secure channel (TLS).
- This setup creates an encrypted pipe for safe data transfer; reuse reduces repeated delay.

## 4. CDN Processing (Cache Hit vs Miss)
- CDN edge checks its cache for the requested resource.
- Hit: edge returns cached content fast. Miss: edge forwards the request to the origin server.

## 5. Load Balancer
- The load balancer receives origin requests and directs them to healthy app servers.
- It helps spread work evenly so no single server is overloaded.

## 6. Application Layer
- The app server validates and processes the request, running business logic.
- It decides which data is needed and whether to use the cache or query the database.

## 7. Cache Layer (Redis)
- App checks an in-memory cache (Redis) for frequently used data first.
- If data exists (cache hit), the app uses it to respond faster; otherwise it falls back to the DB.

## 8. Database Layer
- The database stores persistent data and answers queries the cache misses.
- DB responses are the authoritative source and are used to rebuild cache entries when needed.

## 9. Response Flow Back
- App assembles the HTTP response and sends it back via LB and CDN to the client.
- The CDN may store the response for future requests before the client receives it.

## 10. Where Latency Happens
- DNS lookup: slow name resolution adds initial delay.
- Connection setup: TCP/TLS handshakes add round-trip time.
- CDN miss/origin trip: fetching from origin takes more time than edge cache.
- App/DB work: data processing and slow queries add server-side delay.

## 11. Where Failures Can Occur
- DNS failures: domain cannot be resolved.
- CDN errors: misconfiguration or missing content.
- Load balancer faults: bad health checks or routing issues.
- Cache/DB problems: service down or slow queries.

## 12. Where Scalability Is Introduced
- CDN: global edges handle many reads at low cost.
- Load balancer + App: add more app servers horizontally.
- Cache: increase capacity or add clustering for more reads.
- Database: read replicas and sharding to handle larger load.

## 13. Simple ASCII Architecture Diagram
```
Client
  |
  v
DNS Resolver
  |
  v
CDN Edge (cache + TLS)
  |
  v
Origin Load Balancer
  |
  v
Application Servers
  |
  v
Redis Cache  <-- (app checks cache first)
  |
  v
Database
  |
  v
Client (response)
```

## 14. Interview Questions
- Q1: Walk me through what happens when a user opens https://example.com
  - Hint: Mention DNS → CDN edge → LB → App → Cache → DB → Response (one-line flow and a brief note on cache hits vs misses).

- Q2: How does a CDN help system performance?
  - Hint: Explain cache hits reduce origin load and lower latency; cache keys and TTL control what is stored.

- Q3: Where would you add scaling in this architecture?
  - Hint: Point to CDN for reads, add app servers behind LB, scale Redis with clustering, use DB replicas or sharding for reads/writes.

- Q4: If users see slow pages (high p99), what would you check first?
  - Hint: Check DNS and CDN hit ratio, connection setup, origin latency (app/DB), and recent deployments or config changes.

(End of notes)
