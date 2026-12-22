# Security

## What the token can do
`MCP_TOKEN` authorizes every tool, including `shell_run` and `file_write`. With the default full sudo mode, anyone who holds it controls the whole server. Treat it as a root password.

## Good practice
- Generate the token on your own server. Nothing is shared between installs.
- Never paste it into a chat, issue, screenshot or video. Mask it before recording.
- Keep `shell_run` and `file_write` on "ask first" in Claude's connector permissions.
- Use `--sudo limited` if you want a more cautious setup.
- Only ports 22, 80 and 443 should be open. The MCP service listens on localhost and Apache proxies `/mcp`.
- Turn on Cloudflare in front and restrict `/mcp` once your setup works.
- Replace the token if it was ever exposed. A rotation command is planned. Until then, change it in the credentials file and the Apache key check, then reload Apache.

## Reporting a vulnerability
Email: SECURITY-CONTACT-TO-BE-ADDED. Please don't open a public issue for security problems.
