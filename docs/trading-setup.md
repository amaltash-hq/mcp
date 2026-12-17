# Amaltash Trading: setup and how it works

<!-- AMA-13044 (2026-12-16): moved here from trading/README.md. The plugin
directory refuses any text change to a plugin README that holds code blocks,
commands or web addresses, so the plugin README stays plain prose and the
technical steps live here, outside the plugin folder. -->

## Install

> A step-by-step walkthrough lives in [`install-guide.html`](../trading/install-guide.html)
> — open it in a browser.

1. **Add the plugin** in Claude Code:
   ```
   /plugin marketplace add amaltash-hq/mcp
   /plugin install trading@amaltash
   ```
2. **Connect** — run `/mcp`, pick **amaltash**, choose **Authenticate**, and
   approve in the browser that opens. No token to copy.

The bundled `.mcp.json` points at `https://mcp.amaltash.com/mcp` with no
credentials, so the first request triggers Claude's OAuth flow: it discovers the
authorization server, signs you in, and stores an encrypted, auto-refreshed
token for you.

### Headless / CI

Where no browser is available, connect with a personal token instead. Mint one
at **Settings → Security → Claude connector → Create token** (`amat_…`, shown
once), then:

```bash
claude mcp add --transport http amaltash \
  https://mcp.amaltash.com/mcp \
  --header "Authorization: Bearer amat_…"
```

## Try it

> "Show my Amaltash account, then create a momentum strategy on SPY and
> backtest it."

Claude will read your account, `create_strategy`, and `backtest_strategy`
(returning metrics + an equity curve).

## How it works

```
Claude ──(MCP over HTTPS, OAuth 2.1)──▶ mcp.amaltash.com  ──▶  Amaltash API
        first call → 401 + discovery → sign in once → encrypted token, auto-refreshed
```

`mcp.amaltash.com` is an OAuth resource server: a tokenless request returns a
discovery challenge that Claude uses to run the sign-in (auth-code + PKCE) flow.
The minted token rides the same security model as everything else — revoke it
from **Settings → Security → Claude connector**, or `/mcp` → Clear
authentication. (Headless setups send a personal `amat_…` token as a Bearer
header instead.)

