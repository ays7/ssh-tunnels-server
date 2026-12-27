<h1 align="center">ssh-tunnels-server</h1>

<p align="center">
  Hardened, minimal Alpine Linux SSH bastion built exclusively for secure, high-throughput port forwarding into private networks and clusters.
</p>

<p align="center">
  <a href="https://github.com/ays7/ssh-tunnels-server/blob/main/LICENSE"><img src="https://badgen.net/github/license/ays7/ssh-tunnels-server" alt="License"></a>
  <img src="https://img.shields.io/badge/size-~18MB-brightgreen" alt="Image size">
  <img src="https://img.shields.io/badge/arch-amd64%20%7C%20arm64-blue" alt="Architectures">
</p>

## Capabilities

- **Minimal Alpine Footprint (~18MB)** — Built on Alpine Linux with only `openssh`, `shadow`, and `tini`.
- **Zero-Shell Lockdown** — Interactive shells and remote command execution are disabled via `/usr/local/bin/nologin-tunnel` and `PermitTTY no`. Connecting without `-N` prints a status MOTD and holds the session open cleanly with `sleep infinity` until you disconnect.
- **Strict Forwarding Controls** — Permits local port forwarding (`-L`) and dynamic SOCKS5 proxies (`-D`) only. Reverse forwarding (`-R`), Unix socket forwarding, tunnel devices, and `GatewayPorts` are disabled.
- **Destination Whitelisting** — Restrict allowed forward targets to specific `host:port` pairs using `SSH_PERMIT_OPEN`.
- **Key-Only Auth & IP Filtering** — Password login and root login are disabled. Access is controlled via SSH public keys (`AUTHORIZED_KEYS` or mounted `authorized_keys`) and `ALLOWED_IPS`.
- **Unprivileged & Persistent** — Runs tunnels as a non-root user with configurable `PUID`/`PGID` and persists RSA, ECDSA, and Ed25519 host keys via `SSH_HOST_KEY_DIR`.
- **Tuned for Tunnel Performance** — IPv4-first (`AddressFamily inet`), `IPQoS none`, `Compression no`, `UseDNS no`, AES-GCM cipher prioritization, `curve25519-sha256` key exchange priority, and raised session/startup limits.
- **Multi-Arch Images** — Published for `linux/amd64` and `linux/arm64` on GHCR and Docker Hub.

## Images

| Registry | Image | Tags |
| :--- | :--- | :--- |
| GitHub Container Registry | `ghcr.io/ays7/ssh-tunnels-server` | `latest`, `<major>`, `<major>.<minor>`, `<major>.<minor>.<patch>` |
| Docker Hub | `ays57/ssh-tunnels-server` | `latest`, `<major>`, `<major>.<minor>`, `<major>.<minor>.<patch>` |

Multi-arch images are built and published on SemVer tag pushes (e.g. `1.17.7`); prerelease tags push only the exact tag. Pushes and pull requests to `main` run `linux/amd64` build checks only.

## Quick Start

```sh
docker run -d \
  --name ssh-tunnel \
  --restart unless-stopped \
  -p 12345:2222 \
  -e ALLOWED_IPS="AllowUsers tunnel@*" \
  -e AUTHORIZED_KEYS="$(cat ~/.ssh/id_ed25519.pub)" \
  -v ./ssh_host_keys:/etc/ssh/ssh_host_keys \
  ghcr.io/ays7/ssh-tunnels-server:latest
```

### Connecting & Creating Tunnels

**Local port forward (`-L`) — with status MOTD**
```sh
ssh -p 12345 -L 8080:target-service:80 tunnel@myserver.test
```
Prints the tunnel banner/MOTD and holds the connection open until you press `Ctrl+C` without exposing a shell.

**Local port forward (`-L`) — quiet mode (`-N`)**
```sh
ssh -N -p 12345 -L 3306:mariadb:3306 tunnel@myserver.test
```
Displays the pre-auth `SSH_BANNER` and skips opening a session channel.

**Dynamic SOCKS5 proxy (`-D`)**
```sh
ssh -N -p 12345 -D 1080 tunnel@myserver.test
```

## Configuration

| Variable | Default | Description |
| :--- | :--- | :--- |
| `AUTHORIZED_KEYS` | *(unset)* | **Required\*** SSH public key(s) permitted to connect. |
| `ALLOWED_IPS` | `AllowUsers tunnel` | OpenSSH `AllowUsers` (or `from`) directive restricting users/IPs. |
| `SSH_USER` | `tunnel` | Unprivileged username used for SSH connections. |
| `SSH_PORT` | `2222` | Listening port inside the container (publish separately). |
| `PUID` | `9999` | UID assigned to `SSH_USER`. |
| `PGID` | `9999` | GID assigned to `SSH_USER` (group name matches `SSH_USER`). |
| `SSH_HOST_KEY_DIR` | `/etc/ssh/ssh_host_keys` | Directory for persisted RSA, ECDSA, and Ed25519 host keys. |
| `SSH_PERMIT_OPEN` | *(unset — all allowed)* | Space- or comma-separated `host:port` destinations permitted for forwarding (e.g. `mariadb:3306 redis:6379`). |
| `SSH_ALLOW_AGENT_FORWARDING` | `no` | Allow SSH agent forwarding (`yes` or `no`). |
| `SSH_BANNER` | `Connected to SSH Tunnel Server.` | Pre-auth banner shown on connect (works with `-N`). Set to text, an in-container file path, or `false`/`none` to disable. |
| `DEBUG` | `false` | Set to `true` to enable shell tracing (`set -x`) and `sshd` `DEBUG` logging. |
| `SSH_ADDRESS_FAMILY` | `inet` | Address family for `sshd` and outbound forwards (`inet`, `inet6`, or `any`). |
| `SSH_IPQOS` | `none` | DSCP/IPQoS marking. `none` avoids `cs1` scavenger deprioritization on tunnels. |
| `SSH_COMPRESSION` | `no` | SSH protocol compression (`yes` or `no`). |
| `SSH_MAX_SESSIONS` | `100` | Maximum multiplexed sessions per connection. |
| `SSH_MAX_STARTUPS` | `100:30:500` | Maximum concurrent unauthenticated connections (`start:rate:full`). |
| `SSH_TCP_KEEPALIVE` | `yes` | Enable TCP keepalive probes (`yes` or `no`). |
| `SSH_CIPHERS` | `aes128-gcm@openssh.com,aes256-gcm@openssh.com,chacha20-poly1305@openssh.com,aes128-ctr,aes192-ctr,aes256-ctr` | Allowed ciphers (hardware-accelerated AES-GCM prioritized first). |
| `SSH_MACS` | `umac-128-etm@openssh.com,umac-64-etm@openssh.com,hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com` | Allowed MAC algorithms. |
| `SSH_KEX_ALGORITHMS` | `curve25519-sha256,curve25519-sha256@libssh.org,diffie-hellman-group16-sha512,diffie-hellman-group18-sha512,diffie-hellman-group14-sha256,sntrup761x25519-sha512@openssh.com,mlkem768x25519-sha256` | Allowed key exchange algorithms (`curve25519-sha256` first). |

### `authorized_keys` Resolution Order

\* `AUTHORIZED_KEYS` is resolved in the following order:
1. **`AUTHORIZED_KEYS` environment variable** (takes precedence if both env var and file are present)
2. **Mounted file at `/authorized_keys`** (copied into `/home/<SSH_USER>/.ssh/authorized_keys`)
3. **Existing file at `/home/<SSH_USER>/.ssh/authorized_keys`**

### `ALLOWED_IPS` Format

Pass a single-line OpenSSH `AllowUsers` (or `from`) directive. Wildcards and CIDR notation are supported (allowed characters: `a-zA-Z0-9@.*_:/?, -`):

```sh
ALLOWED_IPS="AllowUsers *@192.168.1.0/24 *@172.16.0.1 *@10.0.*.1"
```

### Host Key Persistence

On first start, if any of the RSA, ECDSA, or Ed25519 keys are missing from `SSH_HOST_KEY_DIR`, they are generated automatically. Mount a persistent volume to `/etc/ssh/ssh_host_keys` to prevent host-key-change warnings across container recreations.

## Docker Compose Examples

### Inline `AUTHORIZED_KEYS` with `SSH_PERMIT_OPEN`

```yaml
services:
  mariadb:
    image: mariadb:10.11
    networks:
      - database
    environment:
      MARIADB_ROOT_PASSWORD: "myrootpassword"

  ssh:
    image: ghcr.io/ays7/ssh-tunnels-server:latest
    ports:
      - target: 2222
        published: 2222
        mode: host
    environment:
      AUTHORIZED_KEYS: |
        ssh-ed25519 AAAAC3NzaC1lZDI1NTE5... user-a
        ssh-ed25519 AAAAC3NzaC1lZDI1NTE5... user-b
      ALLOWED_IPS: "AllowUsers tunnel@192.168.1.0/24"
      SSH_PERMIT_OPEN: "mariadb:3306"
    volumes:
      - ./ssh_host_keys:/etc/ssh/ssh_host_keys
    networks:
      - database

networks:
  database:
```

### Mounted `/authorized_keys` File

```yaml
services:
  mariadb:
    image: mariadb:10.11
    networks:
      - database
    environment:
      MARIADB_ROOT_PASSWORD: "myrootpassword"

  ssh:
    image: ghcr.io/ays7/ssh-tunnels-server:latest
    ports:
      - target: 2222
        published: 2222
        mode: host
    environment:
      ALLOWED_IPS: "AllowUsers tunnel@1.2.3.4"
      SSH_PERMIT_OPEN: "mariadb:3306"
    configs:
      - source: ssh_authorized_keys
        target: /authorized_keys
        mode: 0600
    volumes:
      - ./ssh_host_keys:/etc/ssh/ssh_host_keys
    networks:
      - database

configs:
  ssh_authorized_keys:
    file: ./authorized_keys

networks:
  database:
```

## Performance & Client Tuning

### Server Defaults

- **`AddressFamily inet`** — Avoids Alpine `musl` A/AAAA IPv6 lookup delays and SYN timeouts on IPv4-only container networks.
- **`IPQoS none`** — Prevents OpenSSH from tagging non-interactive tunnel traffic with DSCP `cs1` ("Lower Effort"), which Wi-Fi routers, ISPs, and cloud hypervisors often throttle or drop.
- **`Compression no`** — Removes single-threaded compression CPU overhead and buffering latency for database, API, and TLS streams.
- **`UseDNS no`** — Skips reverse DNS lookups on client IPs at connection time.
- **AES-GCM & `curve25519-sha256` First** — Prioritizes hardware-accelerated ciphers (AES-NI / ARMv8 Crypto) and compact KEX messages that avoid fragmentation on lower-MTU bridge/VPN networks.
- **High Concurrency** — `MaxSessions 100` and `MaxStartups 100:30:500` accommodate multi-threaded database clients and browser SOCKS proxies.

### Recommended Client `~/.ssh/config`

Server settings govern traffic sent from server to client. Add these options locally to optimize traffic in the client-to-server direction as well:

```ssh
Host myserver.test
    IPQoS none
    Compression no
    Ciphers aes128-gcm@openssh.com,aes256-gcm@openssh.com,chacha20-poly1305@openssh.com

    # Optional: multiplex subsequent tunnels over one connection
    ControlMaster auto
    ControlPath ~/.ssh/sockets/%r@%h:%p
    ControlPersist 10m
```

## Contributing & Issues

- **Bug reports & feature requests:** [GitHub Issues](https://github.com/ays7/ssh-tunnels-server/issues/new/choose)
- **Pull requests:** Fork the repo, make focused changes against `main`, and open a PR.

## Acknowledgements

Originally inspired by [`serversideup/docker-ssh`](https://github.com/serversideup/docker-ssh) by Server Side Up. This repository is now maintained independently as a dedicated Alpine Linux SSH tunneling container.

## License

Licensed under the [GPL-3.0-or-later](./LICENSE) license.
