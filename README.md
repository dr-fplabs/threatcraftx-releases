# ThreatCraftX downloads

Official release downloads for **ThreatCraftX**, a self-hosted manager for
IP and domain block lists. It serves each list as a feed that FortiGate,
Palo Alto Networks, Check Point and F5 BIG-IP firewalls pull automatically.
This repository holds release files only; the source code is not published
here.

## Download

- **[threatcraftx.tar.gz](https://github.com/dr-fplabs/threatcraftx-releases/releases/latest/download/threatcraftx.tar.gz)**:
  the latest release. Needs a Linux server with Docker and Docker Compose.

Older versions are under [Releases](https://github.com/dr-fplabs/threatcraftx-releases/releases).
Each release lists a SHA-256 checksum for every file:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

## Install

Copy the bundle to the server, then:

```bash
tar xzf threatcraftx.tar.gz
cd threatcraftx-*/
./install.sh
```

The installer asks for an admin username and password and the feed username
and password your firewalls will use, generates a TLS certificate, and starts
ThreatCraftX on `https://<your-server>` (HTTP redirects to HTTPS). The
certificate is self-signed at first, so expect a browser warning; replace
`certs/server.crt` and `certs/server.key` with your own for production.

The first build downloads the Python and Nginx base images and Python
packages, so the server needs internet access (or a registry mirror) during
installation. Once running, ThreatCraftX makes no outbound connections, except
to your own mail server if you switch on email notifications.

Sign in at `https://<your-server>/admin/` and enrol an authenticator app
when prompted. The **Setup** page then shows step-by-step instructions for
each firewall type, filled in with your own server address.

## Upgrade

Download the new bundle and run this from your existing install folder:

```bash
./update.sh /path/to/threatcraftx.tar.gz
```

It backs up `data/` first, then rebuilds and restarts. Your settings,
certificates, feeds and license are kept.

## Licensing

ThreatCraftX is **free for one feed**, with every feature included and no
time limit. A license removes the limit: £950 per year per installation, or
a free 30-day trial. If a license expires, every feed keeps being served to
your firewalls.

For licenses, trials and questions: **info@ddrcomputing.co.uk**

More information: [threatcraftx.n2end.co.uk](https://threatcraftx.n2end.co.uk)
