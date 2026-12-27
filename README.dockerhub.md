# ays57/ssh-tunnels-server

[![Docker Pulls](https://img.shields.io/docker/pulls/ays57/ssh-tunnels-server)](https://hub.docker.com/r/ays57/ssh-tunnels-server)
[![Image Size](https://img.shields.io/badge/size-~18MB-brightgreen)](https://hub.docker.com/r/ays57/ssh-tunnels-server)
[![GitHub](https://img.shields.io/badge/GitHub-ays7%2Fssh--tunnels--server-blue?logo=github)](https://github.com/ays7/ssh-tunnels-server)

Hardened, minimal (~18MB) Alpine Linux SSH tunnel server built exclusively for secure port forwarding into private networks and clusters.

---

## Features

- **Zero-Shell Lockdown**: Interactive shells and remote command execution are disabled (`nologin-tunnel` + `PermitTTY no`).
- **Safe Tunnel Holding**: Connect with or without `-N`; sessions without `-N` print a status MOTD and hold open cleanly until disconnected.
- **Strict Port Forwarding**: Local (`-L`) and dynamic SOCKS5 (`-D`) forwarding only; reverse forwarding (`-R`) and `GatewayPorts` are disabled.
- **Destination Whitelisting**: Restrict allowed targets with `SSH_PERMIT_OPEN`.
- **Tunnel Performance Tuning**: IPv4-first (`AddressFamily inet`), `IPQoS none`, `Compression no`, hardware-accelerated AES-GCM ciphers, and `curve25519-sha256` KEX prioritization.
- **Multi-Arch**: Published for `linux/amd64` and `linux/arm64`.

---

## Quick Start

### Docker CLI

```bash
docker run -d \
  --name ssh-tunnel \
  --restart unless-stopped \
  -p 2222:2222 \
  -e ALLOWED_IPS="AllowUsers tunnel@*" \
  -e AUTHORIZED_KEYS="ssh-ed25519 AAAAC3NzaC1lZDI1NTE5... user@client" \
  -v ./ssh_host_keys:/etc/ssh/ssh_host_keys \
  ays57/ssh-tunnels-server:latest
```

### Docker Compose

```yaml
services:
  ssh-tunnel:
    image: ays57/ssh-tunnels-server:latest
    container_name: ssh-tunnel
    restart: unless-stopped
    ports:
      - "2222:2222"
    environment:
      ALLOWED_IPS: "AllowUsers tunnel@*"
      AUTHORIZED_KEYS: "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5... user@client"
      SSH_PERMIT_OPEN: "database:3306 redis:6379"
    volumes:
      - ./ssh_host_keys:/etc/ssh/ssh_host_keys
```

---

## Connecting & Creating Tunnels

### Local Port Forwarding (`-L`)
```bash
ssh -p 2222 -L 3306:database:3306 tunnel@<server-ip>
```
*(Add `-N` to skip session output and display only the pre-auth banner.)*

### Dynamic SOCKS5 Proxy (`-D`)
```bash
ssh -p 2222 -D 1080 tunnel@<server-ip>
```

---

## Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `AUTHORIZED_KEYS` | *(unset)* | **Required\*** Public SSH key(s) permitted to connect. |
| `ALLOWED_IPS` | `AllowUsers tunnel` | OpenSSH `AllowUsers` (or `from`) directive (wildcards and CIDR supported). |
| `SSH_USER` | `tunnel` | Unprivileged SSH username. |
| `SSH_PORT` | `2222` | Listening SSH port inside the container. |
| `PUID` / `PGID` | `9999` / `9999` | UID and GID for `SSH_USER`. |
| `SSH_HOST_KEY_DIR` | `/etc/ssh/ssh_host_keys` | Directory for persisted RSA, ECDSA, and Ed25519 host keys. |
| `SSH_PERMIT_OPEN` | *(unset — all allowed)* | Space- or comma-separated `host:port` allowlist (e.g. `db:5432 redis:6379`). |
| `SSH_ALLOW_AGENT_FORWARDING` | `no` | Allow SSH agent forwarding (`yes` or `no`). |
| `SSH_BANNER` | `Connected to SSH Tunnel Server.` | Pre-auth banner text, in-container file path, or `false`/`none` to disable. |
| `SSH_ADDRESS_FAMILY` | `inet` | Address family (`inet`, `inet6`, or `any`). |
| `SSH_IPQOS` | `none` | DSCP/IPQoS marking (`none` avoids `cs1` scavenger throttling). |
| `SSH_COMPRESSION` | `no` | SSH protocol compression (`yes` or `no`). |
| `DEBUG` | `false` | Set to `true` to enable shell tracing and `sshd` `DEBUG` logging. |

*\* Resolution order: `AUTHORIZED_KEYS` env var → mounted `/authorized_keys` → existing `/home/<SSH_USER>/.ssh/authorized_keys`.*

---

## Source & Documentation

For the full environment variable reference, client tuning recommendations, and Docker Compose examples, visit the [GitHub Repository](https://github.com/ays7/ssh-tunnels-server).
