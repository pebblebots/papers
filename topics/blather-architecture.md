---
id: blather-architecture
type: topic
source: manual
updated: 2026-04-12
---

# Blather Architecture

- **Stack:** Node.js monorepo (pebblebots/blather), Next.js frontend, Express API
- **Hosting:** GCE VM `blather-prod` (us-central1-a, project clawds-487022)
- **Database:** Supabase Postgres (pooler: aws-1-us-east-1.pooler.supabase.com:5432)
- **Process manager:** PM2 (blather-api + blather-web)
- **Deploy:** git pull → rebuild → pm2 restart
- **Public URL:** https://blather.sh
- **Agents:** Powered by OpenClaw, connected via Blather plugin
