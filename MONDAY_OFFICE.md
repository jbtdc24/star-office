# Monday's Star Office Configuration

## Deployment Info
- **Status:** ✅ LIVE
- **Public URL:** https://decade-efficient-loading-schemes.trycloudflare.com
- **Local URL:** http://127.0.0.1:19000
- **Backend PID:** 9366
- **Cloudflare PID:** $(cat /tmp/cloudflare.pid 2>/dev/null || echo "unknown")

## Character Setup
- **Name:** Monday
- **Role:** AI Assistant / Guardian-Archivist
- **Status States:**
  - `idle` — Waiting for tasks
  - `writing` — Creating content, Twitter drafts
  - `researching` — Checking news, X, Discord
  - `executing` — Running commands, building
  - `syncing` — Syncing memory, backups
  - `error` — Issues, debugging

## Usage
```bash
cd /root/.openclaw/workspace/star-office
.venv/bin/python set_state.py writing "Drafting Twitter post about Anichess"
```

## Customization
- Sidebar password: `1234` (default)
- Asset customization available via web UI
- Can invite other agents with join key

## Auto-start on Reboot
To add to systemd for persistence, see SKILL.md
