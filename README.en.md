# Kali Docker Lab – Containerized Cybersecurity Environment

[Français](README.md) | **English**

## 1. Project Overview

This project focuses on designing and deploying a Kali Linux working environment using Docker containerization.

The goal is to provide a dedicated Linux environment for cybersecurity learning and hands-on lab activities without having to install Kali Linux directly on the host operating system or rely on a full virtual machine for this purpose.

The environment is based on a custom Docker image of Kali Linux that includes the XFCE graphical desktop, the XRDP remote desktop service, and various tools required for practical exercises. The graphical interface can be accessed from Windows using a Remote Desktop client.

The lab runs on a Windows 11 computer. WSL2 provides the Linux environment used to manage Docker, while Docker Desktop handles container execution.

## 2. Project Objectives

The main technical objectives are:

- Understand containerization and the differences between containers and virtual machines.
- Build a custom Docker image using a Dockerfile.
- Deploy a Kali Linux container with the XFCE graphical desktop environment.
- Configure XRDP to access the graphical desktop remotely.
- Organize persistent storage using Docker volumes and bind mounts.
- Explore the integration of an OpenVPN connection within the container.
- Understand Docker network interfaces, networking, and routing.
- Examine the Linux capabilities and permissions required for certain network operations.
- Apply security best practices when building and running containers.
- Document configurations, commands, and experimental results.

## 3. Environment Architecture

The environment consists of several complementary layers:

| Component | Purpose |
|---|---|
| Windows 11 Pro | Host operating system |
| WSL2 – Ubuntu | Linux environment used for commands and administration |
| Docker Desktop | Docker engine and container management |
| Custom Kali image | Template used to create the container |
| Kali Linux container | Isolated working environment |
| XFCE | Graphical desktop environment |
| XRDP | Remote desktop access service |
| OpenVPN | VPN connection from within Kali |

### Logical Architecture Diagram

```text
Physical Computer
└── Windows 11 Pro
    ├── Remote Desktop Client
    │   └── localhost:3390
    │
    └── WSL2 – Ubuntu
        └── Docker CLI
            │
            └── Docker Desktop / Docker Engine
                │
                └── Kali Linux Container
                    ├── XFCE
                    ├── XRDP
                    ├── Cybersecurity Tools
                    ├── Network Interface eth0
                    ├── VPN Interface tun0
                    └── Persistent Working Directory
```

This diagram represents the logical organization of the environment. The VPN interface and related services are available when the OpenVPN connection is established.

## 4. Technical Environment

### Hardware and Operating System

- Computer: Surface Laptop 3
- Host operating system: Windows 11 Pro
- Linux environment: WSL2 with Ubuntu
- Container engine: Docker Desktop

### Technologies Used

- Docker
- Dockerfile
- Kali Linux
- Linux
- XFCE
- XRDP
- OpenVPN
- Bash
- Docker networking

## 5. Container Architecture and Operation

The Docker image is built from a Dockerfile that defines the components to install and the configuration of the Kali environment.

A container is then created from this image. The XRDP service is started to make the graphical desktop accessible from Windows.

Host port 3390 is mapped to container port 3389, which is used by XRDP.

The Kali working directory is linked to a host directory through a bind mount. Files saved in this directory remain accessible from Windows, even if the container is removed and recreated, provided that the source directory is preserved.

## 6. Storage and Data Persistence

A shared directory is used to preserve working files:

- Host directory: `/mnt/d/conteneur-kali/kali-gui/data`
- Container directory: `/home/kali/work`

This approach avoids relying exclusively on the container's internal filesystem to store working data.

It is important to distinguish between a Docker image, a running container, and persistent data: the image acts as a template, the container is the running instance, and the shared directory stores working files.

## 7. Networking and VPN Connectivity

The container initially uses Docker's bridge network.

An OpenVPN connection can be established from Kali using an `.ovpn` configuration file. When the tunnel is active, a virtual network interface named `tun0` appears inside the container.

The `eth0` interface corresponds to the network connection provided by Docker, while `tun0` represents the VPN tunnel.

Routes added by the VPN server determine which destinations use the tunnel. The routing table must therefore be checked before concluding that all network traffic is routed through the VPN.

## 8. Container Security

The container configuration must follow the principle of least privilege.

Certain network operations require additional Linux capabilities. In this lab, the `NET_ADMIN` and `NET_RAW` capabilities, along with access to `/dev/net/tun`, are used for the identified networking requirements.

These permissions should only be granted when necessary. The `--privileged` option is not used as the default approach because it grants much broader privileges to the container.

Other security considerations include:

- Never publish passwords or private keys.
- Do not commit VPN configuration files containing sensitive information.
- Keep persistent data separate from build-related files.
- Control the ports exposed by the container.
- Limit the privileges granted to services.
- Keep images and packages up to date.

## 9. Repository Structure

```text
kali-docker-lab/
│
├── README.md
├── README.en.md
├── .gitignore
│
└── docs/
    └── lab-notes.md
```

- `README.md`: French overview of the project, architecture, technologies, and objectives.
- `README.en.md`: English version of the project documentation.
- `.gitignore`: Defines files and directories that should not be tracked by Git.
- `docs/lab-notes.md`: Detailed technical documentation covering implementation steps, executed commands, checks, and observed results.

## 10. Planned Improvements

The lab can be progressively extended through additional experiments:

- Organizing multiple specialized containers within the same environment.
- Creating dedicated Docker networks for practical exercises.
- Deploying target machines or services for lab activities.
- Using Docker Compose to orchestrate multiple services.
- Exploring network segmentation and traffic filtering.
- Improving image and container security.

These items represent potential future improvements and are not necessarily part of the currently deployed configuration.

## 11. Conclusion

This lab provides a practical environment for studying Docker, Linux, and containerization concepts applied to cybersecurity.

It offers hands-on experience with image building, container execution, remote graphical access, persistent storage, network connectivity, and Linux permissions.

The accompanying documentation records the technical decisions, commands, and experimental results to make the project easier to understand and reproduce.
