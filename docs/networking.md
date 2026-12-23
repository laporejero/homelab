# Networking and Remote Access

## Network Configuration

My homelab server is connected to my home network through a wired Ethernet connection.

| Component | Configuration |
|---|---|
| Hostname | `acerlaptop` |
| Network Interface | `enp0s31f6` |
| Connection | Wired Ethernet |
| Static IP | `192.168.254.200` |
| SSH User | `jero` |

I configured a static IP address so I can access my server using the same local IP address instead of having it change whenever the server restarts.

## Remote Access

### SSH

I use SSH to access and manage my Ubuntu Server remotely from my Windows PC. This allows me to run commands and manage the server without needing to connect a monitor or keyboard to it.

I also configured SSH key-based authentication for more secure access.

### Tailscale

I installed Tailscale on my Ubuntu Server and phone so I can access my homelab remotely.

Tailscale creates a private network that allows my connected devices to communicate with each other. I can use it to access my self-hosted applications even when I'm outside my home network.

## Firewall

UFW (Uncomplicated Firewall) manages incoming network connections to my server.

I configured the firewall to deny incoming connections by default while allowing outgoing connections. I also added rules to allow SSH access and restrict access to my self-hosted applications.

Here are some of the application ports I configured:

| Port | Application | Allowed Network |
|---|---|---|
| 3001 | Uptime Kuma | `192.168.254.0/24` |
| 8096 | Jellyfin | `192.168.254.0/24` |
| 8080 | Open WebUI | LAN and Docker network |

These firewall rules help control which devices and networks can access my applications.

### Network Connection

My Ubuntu Server and Windows PC are connected to the home router through an Ethernet switch.

The network connection is arranged as follows:

`Router → Ethernet Switch → Ubuntu Server and Windows PC`

## Network Topology

The following diagram shows how my Ubuntu Server and Windows PC are connected to my home network.

```mermaid
flowchart TD
    Internet((Internet)) --> Router[Home Router]
    Router --> Switch[Ethernet Switch]
    Switch --> Server[Ubuntu Server]
    Switch --> PC[Windows PC]
```