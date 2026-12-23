# Hardware

The homelab runs on a repurposed Acer TravelMate P2510-G2-MG laptop with a faulty LCD display. The machine operates headlessly, with server administration performed remotely.

## Hardware Specifications

| Component | Specification |
|---|---|
| Laptop Model | Acer TravelMate P2510-G2-MG |
| Processor | Intel Core i7-8550U |
| CPU Cores / Threads | 4 Cores / 8 Threads |
| Memory | 8 GB RAM |
| Primary Storage | 119.2 GB NVMe SSD |
| Secondary Storage | 1 TB Western Digital HDD |

## Storage Allocation

The two drives serve different purposes:

- **NVMe SSD:** Used for the operating system and development tools.
- **HDD:** Used for Docker data, media files, and local AI models.

This storage arrangement keeps the operating system and development tools on the SSD while providing additional capacity for application data and larger files.

## Networking Equipment

Aside from the laptop, I also use the following equipment for my homelab network.

| Equipment | Purpose |
|---|---|
| Home Router | Provides the connection to my home network and the internet. |
| Ethernet Switch | Connects the Ubuntu Server and Windows PC to the home network. |
| Ethernet Cables | Connect the router, switch, Ubuntu Server, and Windows PC. |
| External Monitor | Used when I need to access the server locally. |

### Network Connection

My Ubuntu Server and Windows PC are connected to the home router through an Ethernet switch.

The network connection is arranged as follows:

`Router → Ethernet Switch → Ubuntu Server and Windows PC`