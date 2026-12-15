# DEVOPS-6: Shlink Multi-Service Deployment (Plain Docker)

All commands use **`docker` only**, **dummy secrets only** (`dev-only-password`, `intern-dev-api-key-0001`), and **pinned image tags**.

---

## 1. Create Network, Named Volume & Start Containers

```bash
docker network create shlink-net
docker volume create shlink-db-data

docker run -d --name shlink-db --network shlink-net \
  -v shlink-db-data:/var/lib/postgresql/data \
  -e POSTGRES_DB=shlink \
  -e POSTGRES_USER=shlink \
  -e POSTGRES_PASSWORD=dev-only-password \
  postgres:16-alpine

docker run -d --name shlink-redis --network shlink-net \
  redis:7-alpine

docker run -d --name shlink --network shlink-net -p 8080:8080 \
  -e DEFAULT_DOMAIN=localhost:8080 \
  -e IS_HTTPS_ENABLED=false \
  -e DB_DRIVER=postgres \
  -e DB_HOST=shlink-db \
  -e DB_PORT=5432 \
  -e DB_NAME=shlink \
  -e DB_USER=shlink \
  -e DB_PASSWORD=dev-only-password \
  -e REDIS_SERVERS=tcp://shlink-redis:6379 \
  -e INITIAL_API_KEY=intern-dev-api-key-0001 \
  shlinkio/shlink:5.1.6

docker run -d --name shlink-web --network shlink-net -p 8000:8080 \
  shlinkio/shlink-web-client:4.8.1

docker logs shlink --tail 15
```

---

## 2. Self-Test: Ports, Web Client (8000) & DNS Proof (`busybox:1.36`)

```bash
docker network inspect shlink-net --format "{{range .Containers}}{{.Name}} ({{.IPv4Address}}){{println}}{{end}}"
docker port shlink-db
docker port shlink-redis
curl -sI http://localhost:8000 | head -n 5
docker run --rm --network shlink-net busybox:1.36 nslookup shlink-db
docker run --rm busybox:1.36 nslookup shlink-db
```

**Expected results:**
* `docker network inspect shlink-net` lists all four containers (`shlink-db`, `shlink-redis`, `shlink`, `shlink-web`).
* `docker port shlink-db` and `docker port shlink-redis` print nothing (no published host ports).
* `curl -sI http://localhost:8000 | head -n 5` returns `HTTP/1.1 200 OK` from `shlink-web`.
* `busybox:1.36 nslookup shlink-db` on `shlink-net` resolves `shlink-db` via Docker's embedded DNS (`127.0.0.11`).
* `busybox:1.36 nslookup shlink-db` on the default `bridge` fails (`Can't find shlink-db: No answer`).

---

## 3. Smoke Test (S1 – S4)

```bash
KEY=intern-dev-api-key-0001
H=http://localhost:8080

curl -s $H/rest/health
curl -s -X POST $H/rest/v3/short-urls \
  -H "X-Api-Key: $KEY" -H "Content-Type: application/json" \
  -d '{"longUrl":"https://example.com","customSlug":"smoke"}'
curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" $H/smoke
sleep 2
curl -s -H "X-Api-Key: $KEY" $H/rest/v3/short-urls/smoke/visits
```

**Expected results:**
* `/rest/health` returns `{"status":"pass","version":"5.1.6",...}`.
* `POST /rest/v3/short-urls` returns JSON with `"shortCode":"smoke"`.
* `GET /smoke` returns `302 https://example.com/`.
* `GET /rest/v3/short-urls/smoke/visits` returns `"totalItems":1` (or higher).

---

## 4. Failure Case: Stop & Restart Database

```bash
docker stop shlink-db
curl -s -w "\nHTTP %{http_code}\n" $H/rest/health
docker logs shlink --tail 15
docker start shlink-db
sleep 3
curl -s -w "\nHTTP %{http_code}\n" $H/rest/health
```

**Expected results:**
* While `shlink-db` is stopped, `/rest/health` returns `{"status":"fail","version":"5.1.6",...}` and `HTTP 503`.
* After `docker start shlink-db`, `/rest/health` returns `{"status":"pass","version":"5.1.6",...}` and `HTTP 200`.

---

## 5. Persistence Test (S5): Remove & Recreate `shlink-db`

```bash
docker rm -f shlink-db
docker run -d --name shlink-db --network shlink-net \
  -v shlink-db-data:/var/lib/postgresql/data \
  -e POSTGRES_DB=shlink \
  -e POSTGRES_USER=shlink \
  -e POSTGRES_PASSWORD=dev-only-password \
  postgres:16-alpine
sleep 3

curl -s -w "\nHTTP %{http_code}\n" $H/rest/health
curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" $H/smoke
curl -s -H "X-Api-Key: $KEY" $H/rest/v3/short-urls/smoke/visits
```

**Expected results:**
* Because `shlink-db` mounts the named volume `shlink-db-data`, removing and recreating the container does **not** lose data.
* `/rest/health` returns `HTTP 200` (`"status":"pass"`).
* `GET /smoke` still returns `302 https://example.com/`.
* `GET /rest/v3/short-urls/smoke/visits` still returns `"totalItems":1` (or higher).

---

## 6. Clean Up

```bash
docker rm -f shlink-web shlink shlink-redis shlink-db
docker network rm shlink-net
docker volume rm shlink-db-data
docker ps -a
docker network ls
docker volume ls
```
