# Three-Tier Architecture — How It Works

## What is a three-tier architecture?

A three-tier architecture splits an application into three separate layers, each with a single responsibility:

| Tier | Component | Job |
|------|-----------|-----|
| Tier 1 — Presentation | Load Balancer (nginx) | Receives requests from the outside world and distributes them |
| Tier 2 — Application | App Server A + App Server B | Runs the business logic |
| Tier 3 — Data | PostgreSQL Database | Stores and returns data |

No tier talks directly to a tier it is not supposed to reach. The database is never exposed to the internet. The app servers are never exposed to the internet. Only the load balancer is.

---

## Network layout

Two Docker bridge networks are created:

```
Host (Ubuntu)
    |
    | port 8082
    |
[ public_net: 10.10.0.0/24 ]
    |-- Load Balancer  10.10.0.2  (also on app_net)
    |-- Jump Server    10.10.0.3  (also on app_net, SSH on host port 2222)
    |
[ app_net: 10.20.0.0/24 ]  <-- internal: true, no host access
    |-- App Server A   10.20.0.3
    |-- App Server B   10.20.0.4
    |-- Database       10.20.0.5
```

- `public_net` is a normal bridge — the host can reach it via published ports.
- `app_net` is marked `internal: true` — containers on this network cannot reach the internet and the host cannot reach them directly. Only containers that are also attached to this network can talk to them.
- The Load Balancer sits on both networks. It is the only bridge between the outside world and the app tier.

---

## What happens when you run `curl http://localhost:8082/health`

```
You (host)
  |
  | HTTP GET :8082/health
  |
Load Balancer (nginx) — 10.10.0.2
  |
  | nginx picks app1 or app2 in round-robin
  | HTTP GET :8080/health
  |
App Server A (10.20.0.3)  OR  App Server B (10.20.0.4)
  |
  | psycopg2 connects to db:5432
  |
PostgreSQL (10.20.0.5)
  |
  | connection success
  |
App Server returns: {"status": "ok", "app": "app1", "db": "reachable"}
  |
nginx forwards response back to you
```

Three requests in a row return app1 → app2 → app1. This is nginx round-robin load balancing — each new request goes to the next server in the list.

---

## Why round-robin matters

If app1 crashes, nginx will stop sending traffic to it and all requests go to app2. No downtime for the user. This is the core value of a load balancer — it makes the application tier redundant.

---

## Why the database is safe

- `app_net` has `internal: true` in docker-compose.yml. Docker enforces this at the network level — no routing in or out to the host or internet.
- The database port 5432 is only `expose`d (visible inside Docker), never `ports` mapped (visible on host).
- Even if someone reached the host machine, they cannot connect to the database directly.

---

## How this differs from the two-server file transfer demo

| Aspect | two_servers | three_tier_demo |
|--------|-------------|-----------------|
| Entry point | Server A `/upload` | Load Balancer `/health` |
| Host port | 8081 (server A) | 8082 (load balancer) |
| Internal routing | A sends encrypted blob to B | LB round-robins to app1 or app2 |
| Encryption | AES-256-GCM between A and B | No encryption needed (internal trust network) |
| Persistence | Git repository on GitHub | PostgreSQL database (private network) |
| Redundancy | None (single path A→B) | Two app servers behind LB |
| Networks | One private /28 subnet | Two subnets: public DMZ + private app tier |
| Purpose | Secure file delivery | Scalable web application backend |

The two-server demo is about **secure transport** — how to move a file safely between two isolated machines.
The three-tier demo is about **architecture** — how to structure an application so it scales and stays secure by design.

---

## Why port 8082 instead of 80

The Ubuntu host already has a service bound to port 80. Docker cannot bind a container to a host port that is already in use — the container would fail to start. Port 8082 is free on the host. Inside Docker, nginx still listens on port 80. The mapping `8082:80` means: "take traffic arriving at host port 8082 and forward it to container port 80". Nothing inside Docker changes.

---

## Jump server

The jump server (also called a bastion host) is an SSH gateway. It sits on both networks:

- Reachable from the host on port 2222 (`ssh -p 2222 root@localhost`)
- Connected to `app_net`, so from inside the jump server you can SSH into app1 or app2 for debugging

This means an operator never needs to expose app servers directly to the internet. All administrative access goes through the jump server. If you need to lock down access further, you only need to secure one machine.

---

## File structure

```
three_tier_demo/
├── docker-compose.yml       # defines all services, networks, IPs
├── lb/
│   ├── Dockerfile           # builds nginx image
│   └── nginx.conf           # upstream block + round-robin config
├── app1/
│   ├── Dockerfile           # python:3.12-slim, installs deps, runs app.py
│   ├── requirements.txt     # Flask, psycopg2-binary (pinned versions)
│   └── app.py               # Flask app, /health endpoint, DB check
├── app2/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app.py               # identical to app1, APP_NAME env var differentiates
└── db/
    └── Dockerfile           # unused — compose uses postgres:16-alpine directly
```

---

## Key commands

```bash
# Start everything
docker compose up --build -d

# Check all containers are running
docker compose ps

# Test load balancing (run 3 times, watch app1/app2 alternate)
curl http://localhost:8082/health

# SSH into jump server
ssh -p 2222 root@localhost

# View logs for a specific service
docker compose logs app1
docker compose logs lb

# Stop everything
docker compose down
```
