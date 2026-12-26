# Traefik microservices platform

A small application split into three Flask services and an Nginx frontend, sitting behind a single Traefik entry point with Redis caching. I built it to learn what changes when you move from Docker Compose to Kubernetes, and then moved it: PostgreSQL and Redis became StatefulSets with a PersistentVolumeClaim each, and CPU-based Horizontal Pod Autoscalers took the services from 2 to 10 pods under load. A Kubernetes CronJob dumps PostgreSQL to a PersistentVolume every night at 02:00.

**Why it exists:** to answer one question properly, "what breaks when this leaves Compose?" Routing, service discovery, stateful data and autoscaling all behave differently, and I wanted the differences to show up on something small enough to reason about.

## Architecture

```
Internet → Traefik (:80 / :8080) → frontend (:3000)
                                  → user-service (:5000)    ─┐
                                  → product-service (:5001) ─┼→ order-service (:5002) → PostgreSQL / Redis
```

## Services

| Service          | Tech            | Role                                                                 |
|-------------------|-----------------|----------------------------------------------------------------------|
| traefik           | Traefik v2.11   | Reverse proxy / API gateway. Dashboard at `:8080`.                  |
| frontend           | nginx + HTML/JS | Static UI that calls the API through `/api/*`.                      |
| user-service       | Flask + Postgres| CRUD for users (`users_db`).                                        |
| product-service    | Flask + Postgres| CRUD for products + a `/reserve` endpoint to decrement stock.       |
| order-service      | Flask + Postgres + Redis | Validates the user (calls user-service), reserves stock (calls product-service), persists the order, and caches reads in Redis. |
| postgres           | PostgreSQL 16   | One database per service: `users_db`, `products_db`, `orders_db`.   |
| redis              | Redis 7         | Caches order reads (30s TTL) to cut DB load.                        |

Routing is done entirely with **Traefik Docker labels** — no static Traefik config file is needed:

- `PathPrefix('/')` → frontend
- `PathPrefix('/api/users')` → user-service (prefix stripped)
- `PathPrefix('/api/products')` → product-service (prefix stripped)
- `PathPrefix('/api/orders')` → order-service (prefix stripped)

`user-service`/`product-service` sit on both the `web` network (so Traefik can reach them) and the `backend` network (so they can reach Postgres/Redis and each other without being exposed publicly).

## On Kubernetes

Everything runs in the `app4` namespace, described entirely by the manifests in this repository:

- **Stateful data.** PostgreSQL 16 and Redis 7 are StatefulSets, one replica each, with a `volumeClaimTemplate` per pod (500Mi for the database, 1Gi for Redis) so the data survives a pod being replaced. Redis runs with `--appendonly yes`.
- **Stateless services.** `user-service`, `product-service` and `order-service` are Deployments at 3 replicas each; the frontend runs one. Every container declares CPU and memory requests and limits.
- **Autoscaling.** Three HorizontalPodAutoscalers (`autoscaling/v2`), one per Flask service: minimum 2 pods, maximum 10, targeting 50% CPU utilisation.
- **Backups.** A `batch/v1` CronJob (`db-backup`) runs `pg_dump` against the `db-service` every night at `0 2 * * *`, writing to a PersistentVolumeClaim, with the database password read from a Kubernetes Secret rather than written into the manifest.
- **Health.** The database runs a `pg_isready` liveness probe and Redis a `redis-cli ping`. The Flask Deployments do not have readiness or liveness probes yet; see the last section.

Configuration is split the way Kubernetes expects it: non-secret values in a ConfigMap, credentials in a Secret, database initialisation scripts mounted from a ConfigMap into `/docker-entrypoint-initdb.d`.

## Run it locally

```bash
cd microservices-project
docker compose up --build
```

Then open:

- **UI:** http://localhost/
- **Traefik dashboard:** http://localhost:8080/dashboard/

## Try the API directly

```bash
# Health checks
curl http://localhost/api/users/health
curl http://localhost/api/products/health
curl http://localhost/api/orders/health

# List seed data
curl http://localhost/api/users/
curl http://localhost/api/products/

# Create a user
curl -X POST http://localhost/api/users/ \
  -H "Content-Type: application/json" \
  -d '{"name": "Ada Lovelace", "email": "ada@example.com"}'

# Create a product
curl -X POST http://localhost/api/products/ \
  -H "Content-Type: application/json" \
  -d '{"name": "USB-C Cable", "price": 9.99, "stock": 50}'

# Place an order (order-service calls user-service + product-service internally)
curl -X POST http://localhost/api/orders/ \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1, "product_id": 1, "quantity": 2}'

# Read it back (served from Redis cache on repeat calls within 30s)
curl http://localhost/api/orders/1
```

## What happens on `POST /api/orders`

1. `order-service` calls `GET user-service/<user_id>` to confirm the user exists.
2. `order-service` calls `POST product-service/<product_id>/reserve` to atomically
   check and decrement stock (`UPDATE ... WHERE stock >= quantity`).
3. If both succeed, the order is written to `orders_db` in Postgres.
4. The order is cached in Redis (`order:<id>`, 30s TTL) and the `orders:all`
   list cache is invalidated so the next list call reflects the new order.

## Results

- **Scaled from 2 to 10 pods in about 76 seconds** under CPU load, driven by the HPA at a 50% utilisation target.
- **Stateful data survived the move**: PostgreSQL and Redis run as StatefulSets with a PVC each rather than as pods sharing a volume.
- **Backups run on a schedule, not by hand**: the CronJob dumps PostgreSQL every night at 02:00 into a PersistentVolume, password from a Secret.
- **The whole platform is reproducible from the manifests**: one namespace, no click-ops.

## What I would do differently

- **Put a real load generator in the repo.** "About 76 seconds" only means something next to the load that produced it, and that command is not committed.
- **Add readiness and liveness probes to the Flask services.** Right now only the datastores have them, so a pod that is up but not ready still receives traffic.
- **Use a queue for the service-to-service calls.** Three Flask services behind one router taught me where synchronous hops hurt under load.
- **Add metrics and dashboards, not just an HPA.** Scaling on CPU alone hides the failures that matter, like a slow database.
- **Pin the Traefik version and its config as code.** Router configuration that lives in annotations drifts quietly.
- **Test the restore, not just the dump.** A nightly dump that has never been restored is a guess; the next step is a second job that restores the latest dump into a scratch database and checks it.
- **Keep Compose and Kubernetes manifests in step.** Once they diverge, local runs stop predicting cluster behaviour, and that is the whole point of having both.
- **Close the gaps before this is public-facing:** Traefik's dashboard runs with `--api.insecure=true` for local dev and needs auth or disabling, HTTPS should come from Traefik's Let's Encrypt resolver, and `order-service`'s HTTP calls to the other two services need retry and backoff so a rolling restart does not fail requests.
