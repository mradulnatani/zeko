# INCIDENT REPORT

## What happened

On **2026-03-05 between approximately 02:13 AM and 02:24 AM**, the API experienced severe latency and multiple **504 Gateway Timeout errors**.

During this period, Redis command latency increased significantly, which slowed down API responses and eventually caused request failures.

The issue occurred while Redis was performing a **background persistence operation (BGSAVE)** which temporarily increased disk I/O. Once the background save operation completed, system performance gradually returned to normal without manual intervention.

---

## Timeline

### Normal operation

Before the incident, the system was operating normally with low response times.

```
2026-03-05 02:10:55 INFO POST /shorten 200 15ms
2026-03-05 02:12:02 INFO GET /aB3xKp 301 9ms
```

Health checks were passing and Redis was reachable.

```
2026-03-05 02:10:00 INFO Health check passed - Redis: reachable
```

Typical response time during this period: **6–15 ms**

---

### 02:13 - Early warning signs

Response times started increasing.

```
2026-03-05 02:13:18 WARNING POST /shorten 200 87ms - response time elevated
2026-03-05 02:13:45 WARNING GET /Ym9wLz 301 92ms - response time elevated
```

Redis latency also began increasing.

```
2026-03-05 02:14:10 WARNING Redis command latency: 78ms (threshold: 50ms)
```

---

### 02:15 - Performance degradation begins

Redis latency continues to rise and API response times increase.

```
2026-03-05 02:15:22 WARNING Redis command latency: 112ms
2026-03-05 02:15:48 WARNING GET /stats/aB3xKp 200 145ms
```

Health checks indicate Redis is still reachable but slow.

```
2026-03-05 02:15:00 WARNING Health check passed - Redis: reachable (slow)
```

---

### 02:16 - Redis persistence operation begins

Redis started a background save operation.

```
2026-03-05 02:16:05 WARNING Redis BGSAVE in progress - performance may be degraded
```

Response times quickly increased.

```
2026-03-05 02:16:18 ERROR POST /shorten 200 523ms
2026-03-05 02:16:45 ERROR GET /Kx8mNq 301 612ms
```

Redis command latency increased significantly.

```
2026-03-05 02:16:30 ERROR Redis command latency: 489ms
```

---

### 02:17 - Critical performance degradation

Response times became extremely high.

```
2026-03-05 02:17:22 ERROR POST /shorten 200 891ms
2026-03-05 02:17:35 ERROR GET /aB3xKp 301 1203ms
```

Disk I/O pressure was detected during the Redis save process.

```
2026-03-05 02:17:48 WARNING Redis BGSAVE in progress - high disk I/O detected
```

Redis latency continued to spike.

```
2026-03-05 02:18:01 ERROR Redis command latency: 1547ms
```

---

### 02:18 - Request failures begin

API requests started timing out.

```
2026-03-05 02:18:15 ERROR POST /shorten 504 2011ms - gateway timeout
2026-03-05 02:18:22 ERROR GET /Ym9wLz 504 2003ms - gateway timeout
```

Redis commands began timing out.

```
2026-03-05 02:18:30 ERROR Redis command timeout after 2000ms
```

---

### 02:19–02:21 - Health checks fail

Redis became temporarily unresponsive and health checks failed.

```
2026-03-05 02:19:00 ERROR Health check FAILED - Redis: timeout
2026-03-05 02:20:00 ERROR Health check FAILED - Redis: timeout
2026-03-05 02:21:00 ERROR Health check FAILED - Redis: timeout
```

Multiple requests continued to return **504 Gateway Timeout**.

---

### 02:21 - Recovery begins

Redis completed its background save operation.

```
2026-03-05 02:21:18 WARNING Redis BGSAVE completed - disk I/O returning to normal
```

Latency started decreasing.

```
2026-03-05 02:21:30 WARNING Redis command latency: 834ms
2026-03-05 02:22:15 WARNING Redis command latency: 423ms
2026-03-05 02:23:00 WARNING Redis command latency: 198ms
```

---

### 02:24 - System returns to normal

Response times returned to normal levels.

```
2026-03-05 02:24:30 INFO GET /aB3xKp 301 45ms
2026-03-05 02:25:22 INFO POST /shorten 200 14ms
```

Health checks confirmed Redis connectivity.

```
2026-03-05 02:25:00 INFO Health check passed - Redis: reachable
```

---

## Root cause

The root cause was a **Redis background persistence operation (BGSAVE)** that triggered **high disk I/O**.

During this process Redis writes the in-memory dataset to disk. This caused:

* Increased disk usage
* Increased Redis command latency
* Slower API responses
* Request timeouts when Redis became unresponsive

Because the API relies heavily on Redis, the latency directly affected API performance.

(Although Redis BGSAVE is non-blocking, it introduces significant disk I/O and copy-on-write memory overhead. This increased Redis command latency, causing the API (which depends on Redis for most operations) to experience slow responses and eventual request timeouts.)
---

## Impact

Users experienced the following issues:

* Increased API response times (up to **2000 ms+**)
* **504 Gateway Timeout errors**
* Temporary service degradation
* Failed health checks

The most severe impact occurred between **02:16 and 02:21**, with gradual recovery by **02:24**.

Total degraded period: **~10 minutes**

---

## How to prevent this in the future

### 1. Redis monitoring

Implement Redis monitoring using **Prometheus** to track metrics such as:

* Redis command latency
* connected clients
* memory usage

Alerts should trigger when latency exceeds a threshold (e.g., **>50 ms for 2 minutes**).

---

### 2. Infrastructure monitoring

Monitor **disk I/O metrics** to detect heavy persistence operations.

Important metrics:

* disk read/write operations
* disk I/O wait time

Alerts can notify the team when disk I/O usage spikes.

---

### 3. Redis configuration tuning

Adjust Redis persistence settings to reduce heavy snapshot operations.

Possible improvements:

* Increase snapshot intervals
* Use **Append Only File (AOF)** persistence
* Schedule snapshot operations during low traffic hours

---

### 4. Alerting system

Set up automated alerts when:

* API response time exceeds thresholds
* error rate increases
* health checks fail

Alerts can be integrated with tools like **Slack or email notifications**.

---

### 5. Redis replication

Deploy **Redis replicas** to distribute read traffic.

Benefits:

* Reduces load on the primary Redis instance
* Improves availability
* Minimizes performance impact during persistence operations.

---

## Conclusion

The incident was caused by a **Redis background persistence process generating high disk I/O**, which increased Redis command latency and caused API request timeouts.
Once the persistence operation completed, system performance returned to normal automatically. Implementing monitoring, alerting, and improved Redis configuration would help detect and mitigate similar incidents in the future.

