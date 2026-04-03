---
name: claude-static-proxy
description: Pin Claude Code to a dedicated static-IP proxy path on macOS so it does not follow system proxy, Clash, TUN, browser proxy, or other app proxy changes. Use when setting up or repairing a Mac workflow where `claude` must always egress through a fixed SOCKS5 upstream via a local xray listener, or when verifying the fixed Claude egress IP.
---

# Claude Static Proxy

## Workflow

1. Create `~/.claude-proxy` and `~/bin`.
2. Write `~/.claude-proxy/xray-config.json` with:
   - local HTTP inbound `127.0.0.1:17990`
   - local SOCKS inbound `127.0.0.1:17991`
   - fixed upstream SOCKS5:
     - `<STATIC_PROXY_HOST>:<STATIC_PROXY_PORT>`
     - username `<STATIC_PROXY_USERNAME>`
     - password `<STATIC_PROXY_PASSWORD>`
3. Create `~/bin/claude` as a wrapper that:
   - starts xray if `127.0.0.1:17990` is not listening
   - exports `HTTP_PROXY` and `HTTPS_PROXY` as `http://127.0.0.1:17990`
   - exports `NO_PROXY=127.0.0.1,localhost`
   - execs the real Claude binary by absolute path
4. Create `~/bin/claude-ip` as a helper that:
   - starts xray if needed
   - runs `curl -s -x http://127.0.0.1:17990 https://api.ipify.org`
5. Put `~/bin` at the front of PATH.
6. Verify with:
   - `claude --version`
   - `claude-ip`

## Required Files

### `~/.claude-proxy/xray-config.json`

```json
{
  "log": {
    "loglevel": "warning"
  },
  "inbounds": [
    {
      "tag": "claude-http",
      "port": 17990,
      "listen": "127.0.0.1",
      "protocol": "http",
      "settings": {}
    },
    {
      "tag": "claude-socks",
      "port": 17991,
      "listen": "127.0.0.1",
      "protocol": "socks",
      "settings": {
        "auth": "noauth",
        "udp": true
      }
    }
  ],
  "outbounds": [
    {
      "tag": "miya-origin",
      "protocol": "socks",
      "settings": {
        "servers": [
          {
            "address": "<STATIC_PROXY_HOST>",
            "port": <STATIC_PROXY_PORT>,
            "users": [
              {
                "user": "<STATIC_PROXY_USERNAME>",
                "pass": "<STATIC_PROXY_PASSWORD>"
              }
            ]
          }
        ]
      }
    }
  ],
  "routing": {
    "domainStrategy": "AsIs",
    "rules": [
      {
        "type": "field",
        "outboundTag": "miya-origin",
        "network": "tcp,udp"
      }
    ]
  }
}
```

### `~/bin/claude`

Replace `REAL_CLAUDE_PATH` with the actual Claude executable path on the Mac.

```bash
#!/bin/sh

XRAY_BIN="/usr/local/bin/xray"
XRAY_CFG="$HOME/.claude-proxy/xray-config.json"
REAL_CLAUDE_PATH="/absolute/path/to/real/claude"

if ! lsof -iTCP:17990 -sTCP:LISTEN >/dev/null 2>&1; then
  nohup "$XRAY_BIN" run -c "$XRAY_CFG" >/tmp/claude-xray.log 2>&1 &
  sleep 2
fi

export HTTP_PROXY="http://127.0.0.1:17990"
export HTTPS_PROXY="http://127.0.0.1:17990"
export http_proxy="$HTTP_PROXY"
export https_proxy="$HTTPS_PROXY"
export NO_PROXY="127.0.0.1,localhost"
export no_proxy="$NO_PROXY"

exec "$REAL_CLAUDE_PATH" "$@"
```

### `~/bin/claude-ip`

```bash
#!/bin/sh

XRAY_BIN="/usr/local/bin/xray"
XRAY_CFG="$HOME/.claude-proxy/xray-config.json"

if ! lsof -iTCP:17990 -sTCP:LISTEN >/dev/null 2>&1; then
  nohup "$XRAY_BIN" run -c "$XRAY_CFG" >/tmp/claude-xray.log 2>&1 &
  sleep 2
fi

curl -s -x http://127.0.0.1:17990 https://api.ipify.org
```

## Commands

```bash
mkdir -p ~/.claude-proxy ~/bin
chmod +x ~/bin/claude ~/bin/claude-ip
```

Add to `~/.zshrc` or `~/.bashrc`:

```bash
export PATH="$HOME/bin:$PATH"
```

Reload shell:

```bash
source ~/.zshrc
```

## Validation

- `claude --version` must print a Claude Code version.
- `claude-ip` must print the expected static egress IP.

## Constraints

- Do not change system-global proxy settings as part of this setup.
- Do not rely on browser proxy settings.
- Do not rely on the currently selected Clash or system proxy node.
- Always make the wrapper call the real Claude binary by absolute path.
