# Software and Technologies

## Operating System

| Component | Details |
|---|---|
| Operating System | Ubuntu Server 26.04.1 LTS |
| Codename | Resolute Raccoon |
| Architecture | x86_64 |

Ubuntu Server provides the Linux environment for managing the homelab's storage, networking, containers, and self-hosted applications.

## Containerization

| Component | Version |
|---|---|
| Docker Engine | 29.10.2 |
| Docker Compose | 5.8.1 |

Docker Engine runs containerized applications, while Docker Compose defines and manages application configurations and services.

## Networking and Security

| Component | Version / Configuration |
|---|---|
| Tailscale | 1.106.6 |
| UFW | Active |
| SSH | OpenSSH |

Tailscale provides remote access to the homelab through a private network.

UFW (Uncomplicated Firewall) manages incoming network traffic. SSH access is permitted, while application ports are restricted according to configured network rules.

## Local AI

| Component | Version |
|---|---|
| Ollama | 0.40.25 |
| Open WebUI | 0.14.3 |

Ollama is used to run language models locally on the server. Open WebUI provides a browser-based interface for interacting with those models.