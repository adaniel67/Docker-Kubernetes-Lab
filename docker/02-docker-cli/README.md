
# Module 02 — Docker CLI and Container Operations

## Objective

Develop practical proficiency in managing, monitoring, inspecting,
and troubleshooting Docker containers from a CloudOps and DevOps
perspective.

## Environment

- Windows 11
- Visual Studio Code
- PowerShell
- Docker Desktop with WSL2
- Nginx containers
- Local Docker bridge networking

## Status

In progress — verified exercises through December 22, 2026.

## 1. Container Deployment

Deployed two Nginx containers to investigate container lifecycle,
network connectivity, and port publishing.

```powershell
docker run -d --name nginx-lab nginx
docker run -d --name nginx-web -p 127.0.0.1:8080:80 nginx
```

Verified that:

- Detached containers continue running in the background.
- Container ports are not automatically published to the host.
- Host port 8080 forwards traffic to container port 80.
- Binding to 127.0.0.1 restricts published access to localhost.

## 2. Container Lifecycle Management

Practiced and verified the following commands:

```powershell
docker ps
docker ps -a
docker start nginx-lab
docker stop nginx-lab
docker pause nginx-lab
docker unpause nginx-lab
docker restart nginx-lab
```

Key findings:

- Starting an existing container differs from creating a new one.
- Stopping terminates running container processes.
- Pausing suspends processes without terminating them.
- Restarting preserves the container identity.
- Writable filesystem changes survive stop and start operations.

## 3. Networking and Connectivity

Inspected the default Docker bridge network.

```powershell
docker network ls
docker network inspect bridge
docker port nginx-web
```

Observed network configuration:

| Component | Address |
|---|---|
| Bridge subnet | 172.17.0.0/16 |
| Bridge gateway | 172.17.0.1 |
| nginx-lab | 172.17.0.2 |
| nginx-web | 172.17.0.3 |

These addresses reflect the observed lab environment and may change.

Verified container-to-container HTTP connectivity:

```powershell
docker exec nginx-lab curl -I http://172.17.0.3:80
```

Verified host-to-container HTTP connectivity:

```powershell
Test-NetConnection -ComputerName 127.0.0.1 -Port 8080
Invoke-WebRequest -Uri "http://127.0.0.1:8080" -UseBasicParsing
```

Both HTTP connectivity tests returned HTTP 200 OK.

## 4. Logging and Diagnostics

```powershell
docker logs nginx-web
docker logs --tail 5 nginx-web
```

Examined Nginx access logs and distinguished traffic originating
from the Docker bridge gateway and another container.

Observed:

- Host-originated HTTP GET request.
- Container-originated HTTP HEAD request.
- Successful HTTP 200 responses.

## 5. Container Inspection and Process Management

```powershell
docker inspect nginx-lab
docker inspect --format '{{json .State}}' nginx-lab
docker exec -it nginx-lab /bin/sh
docker top nginx-lab
```

Inside the container:

```sh
cat /etc/os-release
cat /proc/1/status
echo $$
exit
```

Verified:

- Debian-based container operating environment.
- Nginx master process running as PID 1.
- Separate master and worker processes.
- Differences between host and container process IDs.
- Interactive shell termination does not stop the application.

The standard Linux `ps` utility was unavailable inside the
minimal container image. Alternative process inspection methods
were used successfully.

## 6. Resource Monitoring

```powershell
docker stats --no-stream
docker inspect --format 'Memory={{.HostConfig.Memory}} NanoCPUs={{.HostConfig.NanoCpus}}' nginx-lab
```

Observed resource utilization:

| Metric | nginx-web | nginx-lab |
|---|---|---|
| CPU | 0.00% | 0.00% |
| Memory usage | 6.172 MiB | 6.746 MiB |
| Reported memory limit | 7.647 GiB | 7.647 GiB |
| Process count | 7 | 7 |

Verified that no explicit memory or CPU limit was configured
for nginx-lab.

The reported memory capacity is shared by the Docker environment
and is not exclusively reserved for either container.

## 7. Filesystem Inspection

```powershell
docker diff nginx-lab
docker ps --size
```

Investigated added and changed filesystem paths, including:

- Nginx temporary directories.
- Application configuration.
- Runtime process ID files.

Observed filesystem sizes:

| Container | Writable layer | Virtual size |
|---|---|---|
| nginx-web | 81.9 kB | 185 MB |
| nginx-lab | 81.9 kB | 185 MB |

Confirmed the distinction between shared image layers and
individual container writable layers.

## 8. Configuration File Management

Copied an Nginx configuration file from the container to Windows:

```powershell
docker cp nginx-lab:/etc/nginx/conf.d/default.conf ./nginx-default.conf
```

Examined the configuration:

```powershell
Get-Content .\nginx-default.conf
```

Copied the file back into a temporary container directory:

```powershell
docker cp ./nginx-default.conf nginx-lab:/tmp/nginx-backup.conf
```

Verified the destination:

```powershell
docker exec nginx-lab ls -l /tmp/nginx-backup.conf
```

These exercises demonstrated configuration extraction and
inspection without modifying the active application configuration
or interrupting service.

Temporary host-side files were removed after verification.

## Operational Relevance

These exercises establish foundational skills applicable to:

- Containerized application troubleshooting.
- Production incident investigation.
- Resource utilization analysis.
- Network connectivity diagnostics.
- Application configuration inspection.
- Future Kubernetes workload operations.
- AWS container services, including ECS and EKS.

## Cost and Safety

- All exercises performed locally.
- No AWS resources provisioned.
- No cloud infrastructure charges incurred.
- No credentials or secrets stored in the repository.

## Related Documentation

- [Troubleshooting Notes](troubleshooting.md)
