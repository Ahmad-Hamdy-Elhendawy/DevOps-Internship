# DEVOPS-6 Notes

## Default Bridge vs. User-Defined Network (`shlink-net`)

* **Default `bridge`:** Containers do not get automatic container-name DNS. They inherit the host's upstream DNS resolver, which has no knowledge of local container names—so `docker run --rm busybox:1.36 nslookup shlink-db` fails (`Can't find shlink-db: No answer`).
* **User-defined bridge (`shlink-net`):** Docker runs an embedded DNS server at `127.0.0.11` inside every container on `shlink-net`. `docker run --rm --network shlink-net busybox:1.36 nslookup shlink-db` resolves `shlink-db` to its current container IP dynamically, allowing `shlink` to reach `shlink-db` and `shlink-redis` by name without hardcoding IPs.

## What Happened When the Database Stopped

1. Stopping `shlink-db` (`docker stop shlink-db`) shut down PostgreSQL while the `shlink` container kept running.
2. Calling `GET /rest/health` returned **HTTP `503`** (`"status":"fail"`) because Shlink's health endpoint actively checks its PostgreSQL connection rather than only checking if the HTTP server is alive.
3. Starting `shlink-db` again (`docker start shlink-db`) brought PostgreSQL back up; `shlink` reconnected to `shlink-db:5432` and `/rest/health` returned **HTTP `200`** (`"status":"pass"`).

## Why a Named Volume (`shlink-db-data`) Is Needed

* Without a volume, PostgreSQL stores data inside the container's writable layer—so `docker rm -f shlink-db` permanently deletes all short URLs, visits, and API keys.
* Mounting the named volume `shlink-db-data` at `/var/lib/postgresql/data` separates the database state from the container lifecycle. Removing and recreating `shlink-db` with `-v shlink-db-data:/var/lib/postgresql/data` preserves `/smoke` and its visit history.
