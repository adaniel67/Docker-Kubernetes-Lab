
# Module 02 — Docker CLI Troubleshooting Notes

## Purpose

Document observed container behavior, diagnostic methods,
technical findings, and resolutions from hands-on Docker exercises.

## Incident 01 — Container Running but Unreachable from Host

### Symptom

The nginx-lab container was running, but its HTTP service
was not accessible directly from Windows on localhost.

### Diagnostics

```powershell
docker ps
docker port nginx-lab
Test-NetConnection -ComputerName localhost -Port 80
```

### Findings

- The container was running successfully.
- Nginx listened on container port 80.
- No host port had been published.
- The host connectivity test failed.

### Root Cause

Container port exposure does not automatically publish
the port to the host operating system.

### Resolution

Deployed a second container with explicit port publishing.

```powershell
docker run -d --name nginx-web -p 127.0.0.1:8080:80 nginx
```

Verified connectivity:

```powershell
Test-NetConnection -ComputerName 127.0.0.1 -Port 8080
Invoke-WebRequest -Uri "http://127.0.0.1:8080" -UseBasicParsing
```

The HTTP request returned status 200 OK.

### Operational Lesson

A running container does not necessarily indicate that
its application is accessible to external clients.

Investigate application listeners, port publishing,
network configuration, and connectivity independently.

---

## Incident 02 — Identifying Network Traffic Sources

### Observation

Nginx access logs recorded different source IP addresses
for host-originated and container-originated HTTP requests.

### Diagnostics

```powershell
docker network inspect bridge
docker logs --tail 5 nginx-web
docker exec nginx-lab curl -I http://172.17.0.3:80
```

### Findings

| Source | Observed IP |
|---|---|
| Docker bridge gateway | 172.17.0.1 |
| nginx-lab container | 172.17.0.2 |
| nginx-web container | 172.17.0.3 |

The host-originated request appeared in the Nginx logs
with the bridge gateway address.

The container-originated request appeared with the
source container's bridge network address.

Both HTTP requests succeeded.

### Operational Lesson

Correlating application logs with network topology
helps establish traffic origin and investigate
connectivity problems.

Container IP addresses should not be assumed permanent.

---

## Incident 03 — Linux Process Utility Unavailable

### Symptom

The following command failed inside nginx-lab:

```sh
ps -ef
```

Observed error:

```text
ps: not found
```

### Diagnostics

Examined the container operating environment:

```sh
cat /etc/os-release
```

The container used a Debian-based operating environment.

### Root Cause

The container image did not include the standard
Linux ps utility.

Minimal container images frequently omit diagnostic
tools available on conventional Linux servers.

### Resolution

Inspected the primary process using the Linux proc filesystem:

```sh
cat /proc/1/status
```

Alternatively, inspected container processes from PowerShell:

```powershell
docker top nginx-lab
```

Verified one Nginx master process and six worker processes.

### Operational Lesson

Avoid installing unnecessary diagnostic packages into
running application containers.

Use existing container capabilities and Docker host-side
diagnostic commands where appropriate.

---

## Investigation 04 — Understanding Reported Memory Limits

### Observation

Both running containers reported a memory limit
of approximately 7.647 GiB.

### Diagnostics

```powershell
docker stats --no-stream
docker inspect --format 'Memory={{.HostConfig.Memory}} NanoCPUs={{.HostConfig.NanoCpus}}' nginx-lab
```

### Findings

```text
Memory=0 NanoCPUs=0
```

No explicit memory or NanoCPU limit was configured
for nginx-lab.

The reported memory capacity represented shared
Docker environment capacity, not exclusively reserved
memory for each container.

### Operational Lesson

Distinguish between actual resource utilization,
configured resource limits, and available host capacity.

---

## Investigation 05 — Container Filesystem Changes

### Objective

Determine which filesystem paths changed during
normal container initialization and operation.

### Diagnostics

```powershell
docker diff nginx-lab
docker ps --size
```

### Findings

Docker reported changes involving:

- Nginx temporary directories.
- Application configuration.
- Runtime PID files.

Each container reported approximately 81.9 kB of
writable-layer storage and a virtual size of 185 MB.

### Operational Lesson

Container writable layers are separate from shared
read-only image layers.

Virtual container sizes cannot simply be added together
to calculate actual disk consumption.

---

## Investigation 06 — Non-Disruptive Configuration Inspection

### Objective

Examine application configuration without interrupting
the running Nginx service.

### Procedure

```powershell
docker cp nginx-lab:/etc/nginx/conf.d/default.conf ./nginx-default.conf
Get-Content .\nginx-default.conf
docker cp ./nginx-default.conf nginx-lab:/tmp/nginx-backup.conf
docker exec nginx-lab ls -l /tmp/nginx-backup.conf
```

### Findings

The configuration was successfully extracted, inspected,
and copied to a temporary container location.

The active Nginx configuration was not overwritten.

The temporary Windows copy was removed after verification.

### Operational Lesson

Docker provides mechanisms to inspect and transfer
application files without requiring an interactive
shell or application restart.

---

## Summary

These investigations reinforce a systematic approach:

1. Establish the observed symptom or behavior.
2. Gather diagnostic evidence.
3. Identify the underlying cause.
4. Apply an appropriate resolution when required.
5. Verify the result.
6. Document findings and operational lessons.

All investigations were performed locally without
provisioning AWS resources.
