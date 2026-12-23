# Storage Management

## Storage Devices

My homelab has two storage devices: a 119.2 GB NVMe SSD and a 1 TB Western Digital HDD.

I decided to use them for different purposes to make better use of the available storage.

| Storage Device | Usage |
|---|---|
| NVMe SSD | Ubuntu Server and development tools |
| 1 TB HDD | Docker data, application files, media, and AI models |

## HDD Configuration

I formatted the HDD with the ext4 filesystem and mounted it at `/mnt/storage`.

I also configured `/etc/fstab` so the drive is automatically mounted whenever the server starts.

## Directory Organization

I created separate directories under `/mnt/storage` to organize the files used by my homelab.

| Directory | Purpose |
|---|---|
| `/mnt/storage/apps` | Docker Compose project files |
| `/mnt/storage/docker` | Docker data and volumes |
| `/mnt/storage/containerd` | Containerd data |
| `/mnt/storage/media` | Media files used by Jellyfin |
| `/mnt/storage/ai-models` | Locally downloaded AI models |

## Docker Storage

I moved Docker's data directory and containerd's storage directory to the HDD instead of keeping them on the NVMe SSD.

I did this because Docker images, containers, and volumes can consume a lot of storage over time. Moving them to the HDD helps preserve the limited space available on the NVMe SSD.

I also configured Docker and containerd to use the HDD storage locations and verified that the changes were working.