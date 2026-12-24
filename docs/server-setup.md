# Server Setup

## 1. Ubuntu Server Installation

I installed Ubuntu Server 26.04.1 LTS on my Acer TravelMate P2510-G2-MG laptop.

### Installation Media

I created a bootable USB installer using:
- **Ubuntu Server ISO:** `ubuntu-26.04.1-live-server-amd64`
- **USB Creation Tool:** balenaEtcher 2.1.9

I used the USB installer to install Ubuntu Server on the laptop's NVMe SSD.

### Initial Installation

During the installation, I selected OpenSSH Server so I could remotely access the machine through SSH.

Since the laptop has a faulty LCD display, I planned to operate it as a headless server and manage it remotely rather than relying on its built-in display.

## 2. Initial Server Configuration

During the initial setup, I configured the server's hostname and user account.

| Configuration | Value |
|---|---|
| Hostname | `acerlaptop` |
| Username | `jero` |
| Operating System | Ubuntu Server 26.04.1 LTS |
| Architecture | x86_64 |

The hostname identifies the server on the network, while the user account is used to log in and administer the system.

## 3. Network Configuration

### Initial Remote Access Issue

Initially, I had trouble accessing my Ubuntu Server remotely through SSH when I connected the laptop directly to my home router.

Fortunately, I had a spare Ethernet switch available. I connected both my Windows PC and Ubuntu Server to the switch, with the switch connected to the home router. After changing the network connection this way, I was able to access the server remotely through SSH.

I kept this network arrangement as the physical connection for my homelab.

I connected the Ubuntu Server to my home network using a wired Ethernet connection.

As part of setting up SSH access, I configured a static IP address so the server would retain the same local network address.

| Configuration | Value |
|---|---|
| Network Interface | `enp0s31f6` |
| Connection Type | Wired Ethernet |
| Static IP Address | `192.168.254.200` |

After configuring the static IP, I verified that the server retained its assigned address after restarting.

## 4. SSH and Firewall Setup

### Initial Server Update

During my first SSH session, I updated the Ubuntu Server to install the available package updates.

### SSH Configuration

I used OpenSSH to remotely access and manage my Ubuntu Server from my Windows PC.

I configured SSH key-based authentication so I could log in using my SSH key instead of a password.

I also disabled password authentication to prevent password-based SSH logins.

### UFW Configuration

UFW (Uncomplicated Firewall) was already installed and I configured it to manage incoming network connections.

I configured the firewall with the following default policies:

| Rule | Policy |
|---|---|
| Incoming Connections | Deny |
| Outgoing Connections | Allow |

I also allowed SSH connections through the firewall so I could continue managing the server remotely.

As I installed more applications, I added firewall rules to allow access to their respective ports from specified network ranges.

## 5. Storage Configuration

I prepared the 1 TB HDD to provide additional storage for my homelab.

### HDD Preparation

I wiped the existing partition table and created a new GPT partition table on the HDD. I then created a single partition and formatted it with the ext4 filesystem.

### Mount Configuration

I mounted the HDD at `/mnt/storage` and configured `/etc/fstab` to automatically mount it whenever the server starts.

I used the drive's UUID in `/etc/fstab` so the system can identify the correct partition without relying on its device name.

### Directory Organization

After mounting the HDD, I created separate directories to organize the files used by my homelab.

- `/mnt/storage/apps`
- `/mnt/storage/docker`
- `/mnt/storage/containerd`
- `/mnt/storage/media`
- `/mnt/storage/ai-models`

## 6. Docker Installation and Configuration

I installed Docker Engine and Docker Compose to run and manage containerized applications on my homelab.

### Docker Installation

I installed Docker Engine and Docker Compose and verified the installation by running the `hello-world` container.

### Docker Storage Configuration

By default, Docker stores its data under `/var/lib/docker`. Since I wanted to preserve space on the NVMe SSD, I configured Docker to use the HDD instead.

I also moved containerd's data directory to the HDD.

The storage locations are:

| Component | Storage Location |
|---|---|
| Docker | `/mnt/storage/docker` |
| Containerd | `/mnt/storage/containerd` |

I configured Docker and containerd to use these locations and verified that the changes were working.

### Application Directories

I created `/mnt/storage/apps` to keep the Docker Compose configuration files for my self-hosted applications organized separately.

## 7. Uptime Kuma Installation

I installed Uptime Kuma using Docker Compose to monitor the availability of my homelab services.

I created a separate application directory at `/mnt/storage/apps/uptime-kuma` to store its Docker Compose configuration.

### Configuration

| Component | Configuration |
|---|---|
| Docker Image | `louislam/uptime-kuma:2` |
| Container Name | `uptime-kuma` |
| Web Interface Port | `3001` |
| Data Storage | Docker volume |

I configured UFW to allow access to port `3001` from my local network (`192.168.254.0/24`).

After installation, I accessed the web interface through my server's local IP address and configured monitors to check the availability of SSH.

## 8. Jellyfin Installation

After setting up Uptime Kuma, I installed Jellyfin using Docker Compose to create a self-hosted media server.

I created a separate application directory at `/mnt/storage/apps/jellyfin` to store its Docker Compose configuration.

### Configuration

| Component | Configuration |
|---|---|
| Docker Image | `jellyfin/jellyfin` |
| Container Name | `jellyfin` |
| Web Interface Port | `8096` |
| Media Storage | `/mnt/storage/media` |
| Configuration | `/opt/jellyfin` |
| Cache | `/opt/jellyfin/cache` |

I configured Jellyfin to access my media directories on the HDD:

- `/mnt/storage/media/movies`
- `/mnt/storage/media/tv-shows`

I mounted these directories as read-only volumes inside the container.

I also configured UFW to allow access to port `8096` from my local network (`192.168.254.0/24`).

After installation, I accessed the Jellyfin web interface and added my media library.

## 9. Tailscale Installation

After setting up Uptime Kuma and Jellyfin, I installed Tailscale on my Ubuntu Server to access my homelab remotely.

Tailscale creates a private network that allows my connected devices to communicate with each other.

### Configuration

| Component | Configuration |
|---|---|
| Software | Tailscale |
| Version | 1.106.6 |
| Server Device | Ubuntu Server |
| Remote Device | Android Phone |

I installed Tailscale on the Ubuntu Server and my phone, then signed in to the same tailnet.

After connecting both devices, I was able to access my self-hosted applications using the server's Tailscale IP address, even when my phone was outside my home network.

## 10. Ollama Installation

After setting up Tailscale, I installed Ollama to run language models locally on my homelab.

### Configuration

| Component | Configuration |
|---|---|
| Software | Ollama |
| Version | 0.40.25 |
| Model | `qwen3.5:4b` |
| Model Storage | `/mnt/storage/ai-models` |
| Default API Port | `11434` |

I downloaded the `qwen3.5:4b` model and configured Ollama to store its models on the HDD instead of the NVMe SSD.

This allows me to run and interact with a language model locally without relying on an external AI service for model inference.

## 11. Open WebUI Installation

After installing Ollama, I installed Open WebUI to provide a browser-based interface for interacting with my locally hosted language models.

I used Docker Compose to run Open WebUI as a container.

### Configuration

| Component | Configuration |
|---|---|
| Software | Open WebUI |
| Version | 0.14.3 |
| Docker Image | `ghcr.io/open-webui/open-webui:main` |
| Container Name | `open-webui` |
| Network Mode | Host |
| Web Interface Port | `8080` |
| Ollama API | `http://127.0.0.1:11434` |

I configured Open WebUI to connect to Ollama through its local API endpoint.

I also configured UFW to allow access to port `8080` from my local network and the Docker network.

After installation, I accessed Open WebUI through a browser using the server's IP address and was able to interact with my locally hosted language model.