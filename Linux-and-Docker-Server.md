Run a Cross-Com server on Linux: in Docker with one command, or as a single program. Good for a VPS, a home server, or a community open to the public.

This page is the short version. **[docs/hosting.md](https://github.com/JDevWebb/cross-com-enhanced/blob/main/docs/hosting.md)** in the repository has every detail: the API, players' logs, connection records, sharing a machine with another game's server.

## What you need

- A Linux machine players can reach: a VPS (1 CPU and 512 MB of memory are plenty), or a PC at home with its ports forwarded.
- **TCP 80** (and **443** for HTTPS with a domain) and **UDP 21030 to 21047** open to players (21032 and up are [the relay's](Your-Connection#the-relay)).
- Docker with the compose plugin (for the Docker way), or the release's `crosscom-server-linux-x86_64`.

> [!NOTE]
> Players must reach the server at its own address. **Docker Desktop on macOS or Windows** changes the addresses players' packets seem to come from, which breaks players connecting to each other: host on Linux, on a VM with a bridged network, or with the [Windows server program](Windows-Dedicated-Server).

## Three ways to give it HTTPS

The launcher and the client talk to a server on the internet over HTTPS only. Pick one:

| | How | Players set up with |
|---|---|---|
| **A domain, with Caddy** (best for a public server) | `docker/compose.https.yaml`: Caddy gets a free Let's Encrypt certificate | `play.example.org` |
| **Its own certificate** (no domain needed) | `https_port` = `http_port` in the settings | A [join code](Join-Codes): `203.0.113.10#<fingerprint>` |
| **None** (only for your network or VPN) | Nothing | Its address: `192.168.1.20` |

## With Docker

In a copy of the repository:

```sh
git clone https://github.com/JDevWebb/cross-com-enhanced
cd cross-com-enhanced
cat > docker/.env <<END
CROSSCOM_PUBLIC_ADDRESS=203.0.113.10
CROSSCOM_SIGNUP=true
CROSSCOM_SIGNUP_CODE=$(openssl rand -base64 12)
END
docker compose -f docker/compose.yaml up -d
```

`CROSSCOM_PUBLIC_ADDRESS` is the address players connect to (the machine's public address, or a name). `docker/.env` is read by every compose command, and isn't committed.

Then one of:

- **HTTPS with a domain**: point a domain's `A` record at the machine, open TCP 80 and 443, and:
  ```sh
  echo CROSSCOM_DOMAIN=play.example.org >> docker/.env
  docker compose -f docker/compose.yaml -f docker/compose.https.yaml up -d
  ```
  Use both `-f` files for every later compose command (`logs`, `exec`, `down`).
- **Its own certificate** (a join code): add `CROSSCOM_HTTPS_PORT=80` to the server's environment in `docker/compose.yaml` (or `https_port = 80` in `crosscom-server.toml` in the `data` volume), and start it again. The fingerprint is in its log: `docker compose -f docker/compose.yaml logs | grep certificate`.

Logs: `docker compose -f docker/compose.yaml logs -f`. Upgrading: `git pull`, then `docker compose -f docker/compose.yaml up -d --build`; accounts and stats stay in the volume.

## Without Docker

Download `crosscom-server-linux-x86_64` from the [latest release](https://github.com/JDevWebb/cross-com-enhanced/releases/latest) (or build it: `cargo build --release -p crosscom-server`), and write `crosscom-server.toml` beside it:

```toml
public_address = "203.0.113.10"
signup = true
signup_code = "at least 12 random characters"
https_port = 80          # its own certificate: players join with a join code
```

```sh
chmod +x crosscom-server-linux-x86_64
sudo setcap cap_net_bind_service=+ep ./crosscom-server-linux-x86_64   # port 80 without root
./crosscom-server-linux-x86_64 --config crosscom-server.toml
```

To keep it running, a systemd unit:

```ini
# /etc/systemd/system/cross-com.service
[Unit]
Description=Cross-Com server
After=network-online.target
Wants=network-online.target

[Service]
User=crosscom
WorkingDirectory=/var/lib/cross-com
ExecStart=/opt/cross-com/crosscom-server --config /etc/cross-com.toml
AmbientCapabilities=CAP_NET_BIND_SERVICE
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```sh
sudo useradd --system --home /var/lib/cross-com --create-home crosscom
sudo systemctl enable --now cross-com
journalctl -u cross-com -f
```

## The firewall

On the machine (with `ufw`, for example):

```sh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp          # with Caddy
sudo ufw allow 21030:21047/udp   # sign-in, services and the relay
```

On a VPS, also check the provider's own firewall (security groups) allows the same.

## Accounts, news, logs

| | Docker | Without Docker |
|---|---|---|
| Make an account with a password | `docker compose -f docker/compose.yaml exec server /app/crosscom-server --config /srv/crosscom/crosscom-server.toml add-account NAME` | `crosscom-server --config crosscom-server.toml add-account NAME` |
| Players' logs | `… logs list`, `… logs show REPORT`, `… logs stats [--days N]` | the same |
| How joins went | `… connections 30` | the same |
| News | `news.toml` in the `data` volume | `news.toml` beside the database |

See [Server Settings](Server-Settings) for the settings, and [Server Troubleshooting](Server-Troubleshooting) when something's wrong.
