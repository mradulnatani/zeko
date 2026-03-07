# Solutions

## Task 1: Health Check

**What I found:**

The application did not initially expose a dedicated endpoint to verify the health of the service and its dependencies. In a containerized environment, this makes it difficult for Docker to determine whether the application is actually functioning correctly or just running.

Since the application depends on Redis, a proper health check must verify not only that the API process is running but also that Redis is reachable. Without this, the container could appear healthy even if Redis is unavailable.

---

**What I did:**

I implemented a `/health` endpoint in the FastAPI application.
This endpoint performs the following checks:

* Calculates the application's uptime.
* Verifies Redis connectivity using `redis.ping()`.
* Returns a JSON response containing:

  * service status
  * uptime
  * redis status

If Redis is unavailable, the endpoint returns a **503 Service Unavailable** response.

I then configured a Docker health check in `docker-compose.yml` for the API container:

```
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
  interval: 30s
  timeout: 5s
  retries: 3
```

This allows Docker to periodically call the `/health` endpoint to determine whether the container is healthy.

---

**Why:**

A container being "running" does not necessarily mean the application is functioning correctly. Health checks allow Docker to actively monitor the service and detect failures such as dependency outages.

By checking Redis availability through the `/health` endpoint and returning a 503 response when it is unavailable, Docker can correctly mark the container as unhealthy. This mechanism helps ensure that orchestration systems or monitoring tools can detect service failures and respond appropriately.


---

## Task 2: Fix Staging Environment

**What I found**

The staging environment failed when running:

docker compose --env-file .env.staging up --build

The API container repeatedly returned **503 Service Unavailable** responses for the `/health` endpoint and the container status became **unhealthy**.
From the API logs:

redis.exceptions.ConnectionError: Error -3 connecting to redis-staging:6379. Indicated Temprory failure in the name resolution.
This indicates that the application could not resolve the hostname `redis-staging`.
Looking at `.env.staging`:

REDIS_HOST=redis-staging

However, in `docker-compose.yml` the Redis service is defined as:
redis:
image: redis:7-alpine

In Docker Compose networks, containers communicate using the **service name as the hostname**. Since there is no service named `redis-staging`, the API container could not connect to Redis server.
This caused the health endpoint to return **503**, which marked the container as unhealthy.

---

**What I did**

I updated the staging environment configuration to use the correct Redis hostname.

Changed `.env.staging` from:

REDIS_HOST=redis-staging

to:

REDIS_HOST=redis

Then restarted the environment:

docker compose down
docker compose --env-file .env.staging up --build

---

**Why**

Docker Compose provides automatic DNS resolution using **service names**. Since the Redis container is named `redis`, that must be used as the hostname inside the network.
The incorrect hostname `redis-staging` prevented the API from resolving the Redis server, which caused connection failures and health check failures.
After correcting the hostname, the API container was able to connect to Redis successfully and the staging environment started working correctly.



---

## Task 3: Incident Investigation

See `INCIDENT.md`

---

## Production Readiness

For a production environment, I would focus on **observability, reliability, and security**. Here are three concrete improvements I would add to this project.

---

## 1. Monitoring and Alerting

In production, it is critical to detect performance issues before users report them. I would introduce a monitoring stack using **Prometheus and Grafana** to collect and visualize metrics from the API, Redis, and the infrastructure.

Key metrics to monitor would include:

* API response latency
* error rates (especially 5xx responses)
* Redis command latency
* CPU, memory, and disk I/O usage
* container health status

I would also configure alerts so the team is notified when abnormal conditions occur, such as:

* Redis latency exceeding a threshold
* API response time spikes
* health checks failing
* high error rates

This would allow engineers to quickly detect and respond to incidents like the one observed in the logs.

---

## 2. High Availability and Scalability

The current setup has **single points of failure**, especially the Redis instance and the API container. In production, I would improve availability by introducing redundancy.

Improvements would include:

* running multiple FastAPI instances behind Nginx for load balancing
* adding Redis replication with one primary and one or more replicas
* preparing the architecture for horizontal scaling

For example:

Client -> Nginx -> multiple FastAPI containers -> Redis primary + replicas

This ensures that if one API instance fails or traffic increases, the system can continue serving requests reliably.

---

## 3. Improved Security and Production Hardening

The current configuration is functional but lacks several production security measures. I would enhance the system with stronger security controls.

Key improvements would include:

* enabling HTTPS with TLS certificates
* adding security headers in Nginx (Content-Security-Policy, X-Frame-Options)
* hiding the Nginx version (`server_tokens off`), as every opensource project has its own vulnerabilities which can easily be seen on the github issues so it is  better to hide the version so that no one can use those vulnerabilities against us.
* implementing API rate limiting to prevent abuse (the rate limiting can be done both at the webserver level and at api level)
* adding proper authentication and authorization if the API is public

These changes would protect the application from common web vulnerabilities and misuse.




