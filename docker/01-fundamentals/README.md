# Module 1 — Container Fundamentals

## Objective

Develop a practical understanding of Docker architecture, container fundamentals, and basic container lifecycle management.

## Environment

| Component | Configuration |
|---|---|
| Operating System | Windows 11 Enterprise 26H2 |
| Docker Desktop | 4.102.0 |
| Docker Engine | 29.10.1 |
| Backend | WSL 2 |
| Container Runtime | containerd v2.4.2 |
| Docker Context | desktop-linux |
| Development Environment | VS Code and PowerShell |

## Concepts Covered

- Virtual machines versus containers
- Resource efficiency and failure domains
- Docker images and containers
- Read-only image layers and writable container layers
- Copy-on-write and filesystem isolation
- Persistent storage fundamentals
- Docker client-server architecture
- Container registries and image retrieval
- Container lifecycle management
- Process exit codes and logging
- Container metadata and Go templates
- Resource dependencies and safe cleanup

## Practical Exercises

| Exercise | Result |
|---|---|
| Install and configure Docker Desktop | Passed |
| Verify Docker CLI and Engine communication | Passed |
| Pull and execute the hello-world image | Passed |
| Inspect container state and exit codes | Passed |
| Retrieve logs from a stopped container | Passed |
| Query metadata using Go templates | Passed |
| Restart an existing container | Passed |
| Create multiple containers from one image | Passed |
| Assign custom container names | Passed |
| Verify image dependency protection | Passed |
| Remove containers and images safely | Passed |
| Verify empty container and image inventories | Passed |

## Commands Practiced

```powershell
docker --version
docker version
docker ps
docker ps --all
docker run hello-world
docker run --name hello-world-02 hello-world
docker logs gifted_bhabha
docker inspect gifted_bhabha
docker inspect --format '{{.State.OOMKilled}}' gifted_bhabha
docker start gifted_bhabha
docker image ls
docker rm hello-world-02
docker rm gifted_bhabha
docker rmi hello-world
```

## Key Findings

- Multiple independent containers can reference a single locally stored image.
- Stopping a container does not remove it.
- Starting an existing container preserves its identity.
- Container logs remain accessible after normal process termination.
- Docker protects referenced images against ordinary deletion.
- Resolving resource dependencies is preferable to forcing deletion.
- Successful client execution alone does not establish daemon availability.

## AWS CloudOps Relevance

Container fundamentals relate directly to existing cloud operations practices, including resource optimization, blast radius management, persistent storage, service availability, dependency management, and operational troubleshooting.

## Final Verified State

- Running containers: 0
- Stopped containers: 0
- Local images: 0
- Docker Engine: Operational
- AWS resources provisioned: None

## Completion

Practical exercises completed on December 15, 2026.