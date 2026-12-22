# claude-buildkit

One command turns a fresh Debian 13 server into a working site that Claude can operate.

> **Security warning.** The connection token gives full control of your server. Treat it like a root password. Never paste it into a chat, a screenshot or a public repo.
>
> Not affiliated with or endorsed by Anthropic. "Claude" is a trademark of Anthropic.

## What you get

- **Core:** system updates, a build user, firewall (SSH, 80, 443 only), login attempt blocking, automatic security updates, Apache with HTTPS, and standard folders.
- **Claude connection:** an authenticated FastMCP endpoint at `https://YOUR-DOMAIN/mcp` with tools for commands, files, services and your site. The key is checked by Apache before anything reaches the tools.
- **Directory module (`wordpress-directory`):** PHP, database, WordPress, a Listing content type with categories and locations, an owner account and an editor account, a nightly backup, and a CSV importer that previews before it creates anything.

## What you need

- A fresh Debian 13 server with a public IPv4 address (nothing else installed on it).
- A domain or subdomain whose A record points at the server. Turn the Cloudflare proxy off until the certificate is issued.
- A Claude Pro account (for the custom connector).
- Memory: tested on 4 GB. The minimum size is not yet verified.

## Install

```
git clone https://github.com/YOUR-ACCOUNT/claude-buildkit.git
cd claude-buildkit
sudo ./install.sh --domain example.com --email you@example.com --module wordpress-directory
```

Running it again is safe. Passwords and keys are generated on your server once and reused.

Options: `--domain`, `--email`, `--module`, `--admin-user`, `--sudo limited` (default is full), `--skip-cert`, `--force`.

## Get your logins

On the server:

```
sudo cat /root/buildkit-credentials.txt
```

Copy only the `MCP_TOKEN` line when you need it.

## Connect Claude

1. In Claude, open Customize, then Connectors, then Add custom connector.
2. Server URL: `https://YOUR-DOMAIN/mcp`.
3. Set **Sign-in method** to **API key** (not OAuth, not No sign-in) and paste your `MCP_TOKEN`.
4. Add the connector. It should show Connected and list its tools.
5. In a new chat, ask: "Use the connector to list the listings on my site."

Keep `shell_run` and `file_write` set to ask first in the connector's Permissions tab.

## Tools

`buildkit_info`, `file_read`, `file_write`, `list_dir`, `service_status`, `shell_run`, `wp_cli`, `wp_db_query`, `directory_import_csv`

## Status

Tested on Debian 13 (Hetzner, 4 GB). Not yet verified: Hostinger, small servers, `--sudo limited`, and running behind the Cloudflare proxy.

## Paid kits

This base kit is free. Pre-packaged kits with step-by-step PDF guides (directory, knowledge base, transcription, music server and more) are sold separately. See the link in the repo sidebar.

## License

TO BE CHOSEN (MIT or Apache 2.0 suggested).
