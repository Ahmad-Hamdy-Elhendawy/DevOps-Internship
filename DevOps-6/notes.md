# DEVOPS-6 Notes

## Default Bridge vs. User-Defined Network (`shlink-net`)

* **Default network:** Containers do not get internal container-name DNS. They inherit the VM's `/etc/resolv.conf` upstream DNS (`192.168.10.2:53`), which has no knowledge of local container names—so `busybox nslookup shlink-db` failed (`NXDOMAIN` / `No answer`).
* **User-defined network (`shlink-net`):** Provides an embedded container DNS server (`10.89.0.1:53` / `aardvark-dns` on Podman, `127.0.0.11:53` on Docker). `busybox nslookup shlink-db` resolved `shlink-db.dns.podman` to `10.89.0.5` dynamically, allowing `shlink` to reach `shlink-db` and `shlink-redis` by name without hardcoding IPs.

## What Happened When the Database Stopped

1. Stopping `shlink-db` (`d stop shlink-db`) shut down PostgreSQL while the `shlink` container kept running.
2. Calling `GET /rest/health` returned **HTTP `503`** with `{"status":"fail","version":"5.1.6",...}` because Shlink's health endpoint checks its database connection instead of only checking if the HTTP server is alive.
3. Starting `shlink-db` again (`docker start shlink-db`) brought the database back up with its data intact. On the next check, `shlink` reconnected to `shlink-db:5432` and `/rest/health` returned **HTTP `200`** (`"status":"pass"`).
