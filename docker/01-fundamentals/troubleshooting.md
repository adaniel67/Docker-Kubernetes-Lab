# Module 1 — Troubleshooting and Incident Resolution

## Incident 1 — Docker CLI Not Recognized

### Symptom

Following the successful installation of Docker Desktop, PowerShell returned a `CommandNotFoundException` when executing:

```powershell
docker --version
```

### Suspected Root Cause

The existing VS Code process had likely retained outdated PATH environment variables following installation.

### Corrective Action

1. Completely closed all VS Code windows.
2. Relaunched VS Code.
3. Reopened the Docker-Kubernetes-Lab workspace.
4. Retested Docker CLI accessibility.

### Verification

```text
Docker version 29.10.1, build c48360f
```

### Resolution

Resolved without reinstalling Docker or manually modifying environment variables.

---

## Incident 2 — Unexpected WSL Distribution State

### Symptom

The following command reported the Docker Desktop WSL distribution as stopped:

```powershell
wsl -l -v
```

### Investigation

Verified Docker Engine availability using:

```powershell
docker version
docker ps
```

Both commands returned valid responses. Subsequent successful container execution confirmed operational functionality.

### Outcome

Docker Engine functionality was verified. The reason for the reported WSL distribution state remains undetermined.

No unnecessary configuration changes or service restarts were performed.

---

## Incident 3 — Image Removal Dependency Conflict

### Symptom

Attempting to remove an image referenced by existing containers resulted in a dependency conflict.

```powershell
docker rmi hello-world:latest
```

### Error

```text
Error response from daemon: conflict: unable to delete hello-world:latest (must be forced) - container f67dccc580a0 is using its referenced image 1e4c05b897a7
```

### Corrective Action

Identified existing container dependencies and removed the containers individually.

```powershell
docker rm hello-world-02
docker rm gifted_bhabha
```

Verified that the image was no longer marked as in use before removing it.

```powershell
docker rmi hello-world
```

### Verification

Successfully removed the image without using forced deletion.

Final container and image inventories were empty.

---

## Operational Lessons

- Distinguish client accessibility from server availability.
- Validate service functionality before making corrective changes.
- Investigate resource dependencies before deleting resources.
- Prefer minimally invasive troubleshooting methods.
- Avoid unnecessary forced deletion.
- Verify the final state following corrective actions.
- Distinguish confirmed findings from suspected root causes.

## AWS CloudOps Relevance

These exercises reinforce operational practices applicable to AWS environments, including service health verification, dependency management, incident investigation, change management, and post-remediation validation.