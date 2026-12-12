# DEVOPS-6: Shlink Multi-Service Deployment (Plain Docker / Podman)

All commands use **dummy secrets only** (`dev-only-password`, `intern-dev-api-key-0001`) and pinned image tags.  
*(Note: On the Linux VM, `d` is aliased to `podman`.)*

---

## 1. Create User-Defined Network & Start All Four Containers

```bash
# 0. Create the user-defined network
d network create shlink-net

# 1. PostgreSQL (internal only, no -p)
d run -d --name shlink-db --network shlink-net \
  -e POSTGRES_DB=shlink \
  -e POSTGRES_USER=shlink \
  -e POSTGRES_PASSWORD=dev-only-password \
  postgres:16-alpine

# 2. Redis (internal only, no -p)
d run -d --name shlink-redis --network shlink-net \
  redis:7-alpine

# 3. Shlink backend API (published on 8080)
d run -d --name shlink --network shlink-net -p 8080:8080 \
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

# 4. Shlink Web Client (published on 8000 -> container 8080, no env vars)
d run -d --name shlink-web --network shlink-net -p 8000:8080 \
  shlinkio/shlink-web-client:4.8.1
```

---

## 2. Self-Test: DNS Proof (`shlink-net` vs. Default Network)

```bash
d run --rm --network shlink-net busybox nslookup shlink-db
d run busybox nslookup shlink-db
```

### Observed Output

```text
[root@localhost ahmad]# d run --rm --network shlink-net busybox nslookup shlink-db
Server:         10.89.0.1
Address:        10.89.0.1:53

Non-authoritative answer:
Name:   shlink-db.dns.podman
Address: 10.89.0.5

Non-authoritative answer:

** server can't find shlink-db.localdomain: NXDOMAIN

*** Can't find shlink-db.localdomain: No answer

[root@localhost ahmad]# d run busybox nslookup shlink-db
Server:         192.168.10.2
Address:        192.168.10.2:53

** server can't find shlink-db.localdomain: NXDOMAIN

*** Can't find shlink-db.localdomain: No answer
```

*(Port checks for DB and Redis: `d port shlink-db` and `d port shlink-redis` produce no output because neither container publishes host ports.)*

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
curl -s -H "X-Api-Key: $KEY" $H/rest/v3/short-urls/smoke/visits
```

### Observed Output

```text
[root@localhost ahmad]# curl -s $H/rest/health
{"status":"pass","version":"5.1.6","links":{"about":"https://shlink.io","project":"https://github.com/shlinkio/shlink"}}

[root@localhost ahmad]# curl -s -X POST $H/rest/v3/short-urls \
  -H "X-Api-Key: $KEY" -H "Content-Type: application/json" \
  -d '{"longUrl":"https://example.com","customSlug":"smoke"}'
{"shortUrl":"http://localhost:8080/smoke","shortCode":"smoke","longUrl":"https://example.com","dateCreated":"2026-12-12T15:25:30+00:00","tags":[],"meta":{"validSince":null,"validUntil":null,"maxVisits":null},"domain":null,"title":"Example Domain","crawlable":false,"forwardQuery":true,"visitsSummary":{"total":0,"nonBots":0,"bots":0},"hasRedirectRules":false}

[root@localhost ahmad]# curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" $H/smoke
302 https://example.com/

[root@localhost ahmad]# curl -s -H "X-Api-Key: $KEY" $H/rest/v3/short-urls/smoke/visits
{"visits":{"data":[{"referer":"","date":"2026-12-12T15:25:39+00:00","userAgent":"curl/7.76.1","visitLocation":null,"potentialBot":true,"visitedUrl":"http://localhost:8080/smoke","redirectUrl":"https://example.com"}],"pagination":{"currentPage":1,"pagesCount":1,"itemsPerPage":1,"itemsInCurrentPage":1,"totalItems":1}}}
```

---

## 4. Failure Case: Stop & Restart Database

```bash
d stop shlink-db
curl -s -w "\nHTTP %{http_code}\n" http://localhost:8080/rest/health
docker logs shlink --tail 15
```

### Observed Output

```text
[root@localhost ahmad]# d stop shlink-db
shlink-db

[root@localhost ahmad]# curl -s -w "\nHTTP %{http_code}\n" http://localhost:8080/rest/health
{"status":"fail","version":"5.1.6","links":{"about":"https://shlink.io","project":"https://github.com/shlinkio/shlink"}}
HTTP 503

[root@localhost ahmad]# docker logs shlink --tail 15
Initializing database if needed... Success!
Updating database... Success!
Generating proxies... Success!
Clearing entities cache... Success!
Creating first API key... Success!

1797084416198216642     debug   rpc     plugin was started      {"address": "tcp://127.0.0.1:6001", "list of the plugins with RPC methods:": ["informer", "lock", "jobs", "resetter", "app"]}
2026-12-12T14:06:56+0000        DEBUG   jobs            initializing driver     {"pipeline": "shlink", "driver": "memory"}
2026-12-12T14:06:56+0000        DEBUG   jobs            driver ready    {"pipeline": "shlink", "driver": "memory", "start": "2026-12-12T14:06:56+0000", "elapsed": 1}
1797084416200285416     debug   memory  pipeline was started    {"driver": "memory", "pipeline": "shlink", "start": "2026-12-12 14:06:56.200282269 +0000 UTC", "elapsed": "9.599µs"}
[INFO] RoadRunner server started; version: 2025.1.15, buildtime: 2026-06-17T16:05:22+0000
2026-12-12T15:25:30+0000        INFO    server          [2026-12-12T15:25:30.824073+00:00] [e57a826e-8181-430b-b53a-56741e4353a9] Access.INFO - POST /rest/v3/short-urls 200 359
2026-12-12T15:25:39+0000        INFO    server          [2026-12-12T15:25:39.431919+00:00] [ee3ef308-b13b-41b9-98ce-863112e9c056] Shlink.WARNING - Tried to geolocate IP address, but a GeoLite2 db was not found.
2026-12-12T15:25:39+0000        INFO    server          [2026-12-12T15:25:39.612571+00:00] [ee3ef308-b13b-41b9-98ce-863112e9c056] Access.INFO - GET /smoke 302 0
2026-12-12T15:26:06+0000        INFO    server          [2026-12-12T15:26:06.665584+00:00] [4778ab63-7d1d-42a5-9e96-b2b1c59c9bf6] Access.INFO - GET /rest/v3/short-urls/smoke/visits 200 318
```

Restart the database and confirm recovery:

```bash
docker start shlink-db
sleep 3
curl -s -w "\nHTTP %{http_code}\n" http://localhost:8080/rest/health
```

### Observed Recovery Output

```text
[root@localhost ahmad]# docker start shlink-db
shlink-db
[root@localhost ahmad]# sleep 3
[root@localhost ahmad]# curl -s -w "\nHTTP %{http_code}\n" http://localhost:8080/rest/health
{"status":"pass","version":"5.1.6","links":{"about":"https://shlink.io","project":"https://github.com/shlinkio/shlink"}}
HTTP 200
```

---

## 5. Clean Up

```bash
d rm -f shlink-web shlink shlink-redis shlink-db
d container prune -f
d network rm shlink-net
d ps -a
d network ls
```
