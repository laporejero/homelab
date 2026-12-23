# Self-Hosted Applications

Docker runs and manages the applications on my homelab. Each application has its own directory under `/mnt/storage/apps`, where I keep its Docker Compose configuration.

## Jellyfin

Jellyfin is my self-hosted media server. I use it to organize and stream my media files through a web browser or supported devices.

My media files are stored on the HDD under `/mnt/storage/media`, which is mounted into the Jellyfin container.

## Uptime Kuma

Uptime Kuma is a self-hosted monitoring tool that I use to monitor the availability of my server and applications.

I configured monitors for services such as SSH and Jellyfin so I can check whether they are running and accessible.

## Ollama

Ollama allows me to run large language models locally on my homelab without relying on external AI services for model inference.

I downloaded the `qwen3.5:4b` model and configured Ollama to store its models on the HDD under `/mnt/storage/ai-models`.

## Open WebUI

Open WebUI provides a web-based interface for interacting with the language models running through Ollama.

I connected Open WebUI to Ollama so I can access and chat with my local AI models through a browser.

## Docker Compose

I use Docker Compose to manage these applications and their configurations. Each application has its own Compose project directory, making it easier to manage and maintain them separately.