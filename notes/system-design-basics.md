# System Design Basics — Interview Notes

## Key ideas
- **Client–server:** the client (browser/app) sends requests; the server processes them and returns responses. Keep servers **stateless** (no session data in server memory) so any server can handle any request.
- **Load balancer** spreads traffic across multiple servers, so no single machine becomes the bottleneck or a single point of failure.
- **Vertical scaling** = a bigger machine (more CPU/RAM). **Horizontal scaling** = more machines. Horizontal scales further but needs load balancing and stateless design.
- **Caching** stores frequently used data close to the user (browser cache, CDN, in-memory cache like Redis) to cut latency and database load. Main challenge: stale data — use TTL (expiry) and invalidation.
- **CDN (Content Delivery Network)** serves static files (images, CSS, JS) from servers near the user, so pages load faster worldwide.
- **Database scaling:** indexing first, then read replicas (copies for reads), then sharding (splitting data across machines by a key) when one database is not enough.
- **CAP theorem:** a distributed system can guarantee only two of Consistency, Availability and Partition tolerance at the same time — in practice, choose consistency or availability when the network splits.
- **Message queue** (e.g. Kafka, RabbitMQ) lets slow work (emails, notifications, reports) happen asynchronously instead of blocking the user's request.
- **API design:** REST endpoints around resources (`GET /users/5`), correct HTTP status codes, pagination for lists, and versioning (`/api/v1/...`) so old clients keep working.

## How to answer a design question
1. Clarify requirements first: how many users, read-heavy or write-heavy, what must never fail?
2. Sketch the simple version: client → server → database.
3. Find the bottleneck (usually the database or a single server) and fix that one thing.
4. Add caching, load balancing or queues only where the numbers demand it.
5. State trade-offs out loud — interviewers check reasoning, not one "correct" diagram.

## Interview questions
1. How would you design a URL shortener?
   Generate a short unique code for each long URL, store the mapping in a database, redirect on lookup; cache hot links because reads far outnumber writes.
2. Cache vs database — when is a cache wrong?
   When data changes often and must always be fresh (e.g. bank balance). Caches suit read-heavy, slightly-stale-is-okay data.
3. What happens when you type a URL and press Enter?
   DNS lookup → TCP connection → HTTP request → server responds with HTML → browser renders and fetches CSS/JS/images.
4. Monolith vs microservices?
   Monolith: one deployable app, simpler to build and debug. Microservices: independent services that scale and deploy separately, at the cost of network calls and operational complexity.
