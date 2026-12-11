# Darkweb Monitor

Dark web monitoring for credential leaks, mentions, and threat actors.

## Features

- **Tor Integration** - Routes through Tor network via SOCKS5 proxy
- **Multiple Sources** - Ahmia, Torch, Haystack search engines
- **Keyword Monitoring** - Track terms across hidden services
- **Severity Scoring** - Automatic classification (critical/high/medium/low)
- **Identity Rotation** - Automatic Tor circuit rotation
- **Continuous Monitoring** - Configurable interval monitoring

## Installation

```bash
pip install darkweb-monitor
```

Requirements:
- Tor service running (SOCKS5 on 9050, control port 9051)

Or from source:

```bash
git clone https://github.com/username/darkweb-monitor
cd darkweb-monitor
pip install -e .
```

## Usage

```bash
# One-time scan
darkweb-monitor scan --terms "company.com,password,api_key"

# Continuous monitoring
darkweb-monitor monitor --terms "company.com" --interval 3600

# With custom sources
darkweb-monitor scan --terms "credential" --sources ahmia,torch
```

## Configuration

```yaml
terms:
  - "example.com"
  - "password"
  - "api_key"
tor_proxy: "socks5://127.0.0.1:9050"
control_port: 9051
tor_password: ""
max_concurrent: 3
request_timeout: 60
```

## License

MIT
