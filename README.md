# Scaling to 300K Concurrent Users: Migration Patterns & War Stories

Real patterns from scaling a read-heavy platform from 30K to 300K concurrent users (10x growth) while keeping costs under control and maintaining zero downtime.

**Timeline:** 2+ years of infrastructure evolution  
**Scale:** 40M pageviews/day, ~1.5K backend RPS (after CDN), 95%+ cache hit rate

This isn't a framework. It's documented experience from migrations that actually happened, what broke, and how we fixed it.

---

## What's Here

Three deep dives into production migrations:
1. Redis: OOM crashes → Redis Enterprise (50% cost savings)
2. MongoDB: Single instance → Replica set cluster (3.0 → 4.4 upgrade)
3. CDN: CloudFront → Cloudflare (zero downtime, better caching)

Plus patterns for application-layer caching, database optimization, and nightly test environments.

---

## 1. Redis Migration: From OOM Crashes to Redis Enterprise

### The Problem

We hit 300K concurrent users and Redis started throwing OOM errors. I'd never dealt with Redis at this scale and couldn't figure out why it was running out of memory.

### What I Learned (with CTO's help)

- We had zero observability on Redis
- No eviction policies configured
- Memory fragmentation was brutal
- Single instance couldn't handle the write load

### The Solution

Migrated to Redis Enterprise. They reached out when we were desperate, offered proper support, and were 50%+ cheaper than scaling our own cluster.

### Migration Steps (Zero Downtime)

**1. Setup new Redis Enterprise cluster**
- Loaded latest snapshot
- Configured proper eviction (allkeys-lru)
- Added monitoring (finally)

**2. Dual-write with propagation script**
- Redis Enterprise team provided a script that observed writes on old Redis
- Propagated new writes to new cluster in real-time
- This kept data in sync during migration

**3. Backfill existing keys**
- Wrote a script to copy every key from old → new Redis
- Ran it in background while dual-write was active
- Verified key counts matched

**4. Cut over reads first**
- Pointed read traffic to new Redis Enterprise
- Watched for errors, latency spikes
- Let it run for 2 days

**5. Cut over writes**
- Switched write path to new cluster
- Turned off dual-write script
- Migration complete

**Results:**
- 50%+ cost savings
- Proper support and guidance from Redis team
- Early access to new releases
- No more OOM errors

### Key Lesson

Add observability BEFORE you have problems, not after. We were flying blind.

---

## 2. MongoDB Migration: Single Instance → Replica Set + Version Upgrade

### The Problem

Single self-managed MongoDB 3.0 instance. Started as a bottleneck at scale, especially during peak traffic.

### Evolution

**Phase 1: Read/Write Isolation**
- Created a replica set (1 primary + 2 replicas)
- Split read and write paths in application code
- Isolated reads to replicas

**Phase 2: Version Upgrade (3.0 → 4.4)**
- This was my first big project after starting the SRE team
- Upgraded incrementally (can't jump directly)
- Zero downtime by upgrading replicas first, then primary

**Phase 3: Scaling Under Peak Load**
- Even with 2 replicas + primary, peak traffic was crushing us
- Added 2 more replicas → still not enough
- Added one more replica (total: 5 replicas + 1 primary)
- Finally scaled instance size vertically

**Phase 4: Analytics Isolation**
- Created dedicated replica for analytics and reporting
- Stopped analytics queries from impacting user-facing traffic

### Key Lesson

Don't assume your first replica set sizing is right. We had to add 3 more replicas over time as traffic grew. Monitor replica lag closely.

---

## 3. CDN Migration: CloudFront → Cloudflare (Zero Downtime)

### Why We Switched

- Developer-friendly (beautiful dashboards)
- Cost-effective
- Free WAF
- Better DNS service
- Cloudflare Workers = game changer

### The A/B Test Problem

We had an A/B test framework that split traffic into 100 segments (cookie values 1-100). Each segment got a different experience.

**Problem on CloudFront:**
- CDN cached 100 different versions of the same page
- Massive cache duplication
- Higher origin load than necessary

**Solution with Cloudflare:**
- Used Workers to normalize A/B test segments at edge
- Cached only 2-3 versions per page (based on actual A/B test groups, not cookie values)
- Reduced cache footprint by 97%

### Migration Process

**1. Feasibility & PoC**
- Tested Cloudflare on non-critical traffic
- Validated performance and caching behavior
- Confirmed cost savings

**2. Deployed Workers**
- Wrote Workers to handle A/B test segment normalization
- Added cache tag support for selective purging
- Deployment was stupidly easy (single CLI command)

**3. Zero-downtime cutover**
- DNS-based traffic shift (gradual TTL reduction)
- Monitored cache hit rates, origin load, latency
- No user impact

### Surprise Challenge

AWS data egress costs went UP after moving to Cloudflare (traffic leaving AWS to hit Cloudflare edge).

**Fix:**
- Optimized cache headers for different URL patterns
- Used Workers and cache tags to improve hit rates
- Added cache tag-based purging (purge specific content types without clearing everything)

### Results

- Lower CDN costs
- Better cache efficiency (2-3 copies vs 100)
- Free WAF protection
- Easier debugging with Cloudflare dashboards

### Key Lesson

CDN migration isn't just DNS changes. Watch your cloud provider's egress costs and optimize caching accordingly.

---

## 4. Nightly Test Environments: Reusing A/B Test Infrastructure

### The Problem

We needed to test new features on production-like environments before full release. But spinning up separate staging was expensive and didn't reflect real traffic.

### The Solution

Reused our A/B test framework to create 3 nightly environments for 3 different teams.

**How it worked:**
- Cookie values -1, -2, -3 routed to different nightly environments
- Each nightly ran on the same EC2 instances as prod (separate services)
- Teams could test features with internal users before public release

**Deployment flow:**
1. Team deploys feature to nightly (-1, -2, or -3)
2. Internal users test with special cookie
3. Product verifies behavior
4. Promote to A/B test segment (5% of traffic)
5. Gradually increase to 100%

### Key Lesson

Don't build new infrastructure when you can repurpose existing systems. We got 3 test environments for nearly free.

---

## 5. Application-Layer LRU Cache for Live Scores

### The Problem

Live scores product was hitting the database hard during peak games. Query spikes caused tail latency issues.

### Optimizations (in order)

**1. Switched score providers**
- Migrated from one third-party provider to another
- Better API, lower latency

**2. Removed unnecessary dependencies**
- Killed Redis calls that weren't needed
- Optimized slow queries
- Removed DB calls where possible

**3. Connection pooling**
- Added connection pooling for MySQL, MongoDB, Redis
- Stopped opening/closing connections on every request

**4. Application-layer LRU cache**
- Added in-memory LRU cache at application level
- Every DB query checked LRU first
- Cache warmed on first request per match
- Least recently used queries evicted when threshold hit
- Hot match data stayed in memory

**5. Payload optimization**
- Reduced response sizes to cut bandwidth costs

### Results

- Reduced DB load during high-intensity games
- Lower tail latency (p99 improved significantly)
- Infrastructure costs dropped

### Key Lesson

Layer your caching: CDN → Redis → Application LRU → DB. Each layer reduces load on the next.

---

## MySQL Scaling: Single RDS → Read Replicas

### Evolution

**Started:** Single RDS instance (bottleneck during traffic spikes)

**Phase 1:** Added read replica
- Isolated read and write paths in code
- Reads went to replica

**Phase 2:** Analytics replica
- Created separate replica for analytics/reporting
- Stopped long-running queries from impacting user traffic

**Phase 3:** Backup optimization
- Problem: Replica lag during RDS backups
- Solution: Script to create temp RDS instance from latest snapshot, run backup to S3, delete temp instance
- No more replica lag during backups

---

## General Migration Pattern (What Actually Works)

This pattern worked for Redis, MongoDB, and CDN migrations:

**1. Setup new system with latest data**
- Snapshot or full copy
- Configure properly (don't just copy old settings)

**2. Dual-write (if applicable)**
- Write to both old and new
- Script to keep them in sync
- Read from old only

**3. Verify data consistency**
- Row/key counts
- Checksum random samples
- Latency comparisons

**4. Cut over reads first**
- Test with real traffic
- Monitor errors and latency
- Wait 1-2 days minimum

**5. Cut over writes**
- Final switch
- Turn off old system (but don't delete yet)

**6. Monitor for 2+ weeks**
- Keep old system running
- Be ready to rollback
- Delete old infra only after you're confident

---

## Architecture (Simplified)

```
User
  ↓
Cloudflare CDN (33K RPS, 95% cache hit)
  ↓
Cloudflare Workers (A/B test normalization)
  ↓
AWS ALB (~1.5K RPS actual backend load)
  ↓
Application Servers (EC2)
  ↓
Application LRU Cache (in-memory)
  ↓
Redis Enterprise (session, hot data)
  ↓
MySQL Primary + Read Replicas
MongoDB Replica Set (5 replicas + 1 primary)
```

---

## Key Principles (Learned the Hard Way)

1. **Add observability first** - We had to scramble during Redis OOM because we had no metrics
2. **Dual-write before cutover** - Saved us multiple times when new system had issues
3. **Cut over reads before writes** - Lower risk, easier to rollback
4. **Don't delete old infrastructure immediately** - Wait 2+ weeks minimum
5. **Gradual rollout > big bang** - Even for migrations, percentage-based cutover is safer
6. **Layer your caching** - CDN → Redis → App LRU → DB (each layer reduces next layer's load)
7. **Connection pooling everywhere** - Stop opening/closing connections on every request
8. **Optimize for peak load, not average** - Live scores during big games = 10x normal traffic
9. **Reuse existing infrastructure** - Nightly envs using A/B test framework was essentially free

---

## What's Coming

- Migration coordinator scripts (Go)
- Automated data consistency checks
- Cloudflare Workers examples for cache optimization
- Monitoring dashboards for migration health

---

## Status

Initial documentation (March 2026). Will add code examples and automation scripts as I clean them up.

Open to questions about any of these migrations.
