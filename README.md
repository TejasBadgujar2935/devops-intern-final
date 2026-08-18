# DevOps Intern Final Assessment

**Name:** Tejas Badgujar
**Date:** 2026-08-18

## Project Description

This project demonstrates a small end-to-end DevOps workflow using Git, GitHub,
Linux shell scripting, Docker, GitHub Actions, Nomad, and Grafana Loki.

## Repository Structure

```text
devops-intern-final/
├── README.md
├── hello.py
├── Dockerfile
├── scripts/
│   └── sysinfo.sh
├── .github/
│   └── workflows/
│       └── ci.yml
├── nomad/
│   └── hello.nomad
└── monitoring/
    └── loki_setup.txt
```

## 1. Git & GitHub

The repository contains a Python script that prints:

```text
Hello, DevOps!
```

Run locally:

```bash
python hello.py
```

## 2. Linux & Scripting

The `scripts/sysinfo.sh` script displays:

- Current user
- Current date
- Disk usage

Run:

```bash
chmod +x scripts/sysinfo.sh
./scripts/sysinfo.sh
```

On Windows Git Bash:

```bash
bash scripts/sysinfo.sh
```

## 3. Docker

Build the image:

```bash
docker build -t devops-hello:latest .
```

Run the container:

```bash
docker run --rm devops-hello:latest
```

Expected output:

```text
Hello, DevOps!
```

## 4. CI/CD with GitHub Actions

Workflow file:

```text
.github/workflows/ci.yml
```

The workflow runs automatically on push and pull request events and executes:

```bash
python hello.py
```

After pushing the repository, open the **Actions** tab on GitHub to verify the
workflow status.

### CI Status

Replace `YOUR_USERNAME` with your GitHub username:

```markdown
[![CI](https://github.com/TejasBadgujar2935/devops-intern-final/actions/workflows/ci.yml/badge.svg)](https://github.com/TejasBadgujar2935/devops-intern-final/actions/workflows/ci.yml)
```

## 5. Nomad Deployment

The Nomad job is located at:

```text
nomad/hello.nomad
```

Build the Docker image first:

```bash
docker build -t devops-hello:latest .
```

Start a local Nomad development agent:

```bash
nomad agent -dev
```

In another terminal, run:

```bash
nomad job run nomad/hello.nomad
```

Check the job:

```bash
nomad job status hello-devops
```

> The Docker image must be available to the Docker environment used by the
> Nomad client.

## 6. Monitoring with Grafana Loki

The Loki setup notes are available in:

```text
monitoring/loki_setup.txt
```

Start Loki:

```bash
docker run -d --name loki -p 3100:3100 grafana/loki:latest
```

Check readiness:

```bash
curl http://localhost:3100/ready
```

Loki is available at:

```text
http://localhost:3100
```

For actual container-log forwarding, Grafana Alloy can be configured as the
collector and forward logs to Loki.

## 7. DevOps Workflow

```text
Developer
   |
   v
Git / GitHub
   |
   v
GitHub Actions
   |
   +--> Run Python test
   |
   v
Docker Image
   |
   v
Nomad
   |
   v
Running Container
   |
   v
Logs
   |
   v
Loki
```

## Conclusion

This project demonstrates the basic DevOps lifecycle from source control and
Linux scripting through containerization, CI automation, workload deployment,
and centralized logging.
