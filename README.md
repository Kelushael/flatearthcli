# flatearthcli

Portable agentic code CLI. Brain stays on the VPS. Client runs anywhere.

```
ssh <user>@<vps> yhwh-grab | sh
yhwh
```

## What you get

- **`yhwh`** — interactive agentic code shell on `$PATH`. Reads files, writes diffs, runs commands, edits multi-file.
- **Remote brain** — the local CLI calls the Ollama-hosted model over an authenticated HTTPS API. Zero weights on the client.
- **Auto-mode** — detects whether it's running on the VPS (uses localhost) or off-VPS (uses public API + bearer token). One binary, two contexts.

## Install

### From the VPS (one-liner)

On any machine with SSH access to the VPS:

```
ssh <user>@<vps-host> yhwh-grab | sh
```

That emits a self-contained installer to stdout, piped straight to `sh`. It will:

1. Install `pipx` if missing (apt/brew/pip fallback).
2. `pipx install aider-chat`.
3. Drop `yhwh` into `~/.local/bin`.
4. Write the API token to `~/.yhwh-token` (mode `600`).
5. Ensure `~/.local/bin` is on `$PATH`.

Open a new shell (or `export PATH="$HOME/.local/bin:$PATH"`), then:

```
yhwh
```

### Manual

```
git clone https://github.com/hitlergoyim/flatearthcli.git
cd flatearthcli
pipx install aider-chat
cp bin/yhwh ~/.local/bin/
chmod +x ~/.local/bin/yhwh
echo "API_TOKEN=<your-token>" > ~/.yhwh-token
echo "API_URL=https://<your-vps>/ai/v1" >> ~/.yhwh-token
chmod 600 ~/.yhwh-token
```

## VPS side

The VPS needs:

- Ollama bound to `127.0.0.1:11434` with a model pulled (default: `deepseek-coder-v2:16b`).
- nginx terminating TLS, proxying `/ai/` → `http://127.0.0.1:11434/` behind a bearer-token `map` check.
- `/usr/local/bin/yhwh-grab` (from `bin/yhwh-grab`) and `/root/flatearthcli/install.sh.tmpl` in place.
- A token in `/root/.api-token` as `API_TOKEN=<value>`.

Example nginx gate:

```nginx
map_hash_bucket_size 128;
map $http_authorization $flatearth_auth_ok {
    default 0;
    "Bearer <your-token>" 1;
}

location /ai/ {
    if ($flatearth_auth_ok = 0) { return 401 '{"error":"unauthorized"}'; }
    rewrite ^/ai/(.*)$ /$1 break;
    proxy_pass http://127.0.0.1:11434;
    proxy_http_version 1.1;
    proxy_set_header Host localhost;
    proxy_buffering off;
    proxy_read_timeout 600s;
    proxy_send_timeout 600s;
}
```

## Environment

| var | default | purpose |
|---|---|---|
| `YHWH_MODEL` | `deepseek-coder-v2:16b` | Ollama model tag |
| `YHWH_API` | `https://markyninox.com/ai/v1` | Remote API base |
| `YHWH_TOKEN` | — | Bearer token (else read from `~/.yhwh-token`) |
| `YHWH_LOCAL` | auto | `1` forces localhost-direct, `0` forces remote, unset auto-detects |

## Why

- Single source of truth for model state.
- GPU compute stays on one box.
- Same CLI, same behavior, every machine.
- Auth lives behind SSH + bearer — no exposed Ollama, no tokens in shell history.

## License

See `LICENSE`.
