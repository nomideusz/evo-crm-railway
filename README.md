# Deploy and Host Evo CRM on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/evo-crm?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=evo-crm)

[Evo CRM Community](https://github.com/evolution-foundation/evo-crm-community) is the open-source customer service platform from the team behind Evolution API: an omnichannel inbox (WhatsApp, Instagram, Facebook, Telegram, email, SMS, website widget, API), AI agents that answer customers, contacts, pipelines, products, automations, journeys and campaigns. This template runs the full Community stack, release 1.2.0, from the official images, with a bundled Evolution API for WhatsApp and uploads in a Railway bucket.

This is an unofficial template. It is not made, endorsed or supported by Evolution Foundation. "Evo CRM" and "Evolution API" are their trademarks and are used here only to name the software.

## About Hosting Evo CRM

Evo CRM is a set of microservices behind an nginx gateway. This template runs fifteen services and a bucket:

- **Frontend**: the official `evoapicloud/evo-ai-frontend-community:1.2.0` image, the web app you log in to.
- **Gateway**: the official `evo-crm-gateway:1.1.0` image with a small patch: it resolves service names on Railway's private network, sees real client IPs for its rate limits, adds a `/evoflow` route so the Campaigns page can reach EvoFlow from the browser, and refuses Brotli-compressed request bodies.
- **Auth** and **Auth-Worker**: users, roles, sessions, OAuth and MFA (Rails + Sidekiq).
- **CRM** and **CRM-Worker**: conversations, contacts, channels, pipelines, automations (Rails + Sidekiq).
- **Core**: AI agents, folders, API keys and MCP servers (Go).
- **Processor**: runs the AI agents (Python, Google ADK + LiteLLM).
- **Bot-Runtime**: the bot pipeline between the inbox and the agents (Go).
- **EvoFlow**: segments, journeys and campaigns (the official `evo-flow-community:1.2.0` image on a current Node.js 22), with **ClickHouse** for contact events and **RabbitMQ 4.4** as its broker.
- **Evolution-API**: the official `evoapicloud/evolution-api:v2.3.8` image, pre-wired so a new WhatsApp channel connects to it without any URL or key to copy.
- **Postgres 16 with pgvector** and **Redis 7**, each with its own volume.
- **A Railway bucket** for attachments, avatars and chat media.

Migrations run on boot: Auth first, then the CRM waits for Auth's health check before running its own. Every secret (Rails keys, JWT keys, the Fernet key that encrypts AI provider credentials, internal tokens, database, Redis, ClickHouse and RabbitMQ passwords, the Evolution API key) is generated per deployment.

## Common Use Cases

- A WhatsApp support inbox for a team, with conversations assigned to agents and labels, macros and canned responses
- AI agents that answer first-line questions on WhatsApp, Instagram or your website, and hand over to a human
- One inbox for every channel a small business uses, on its own database
- Contact segments, journeys and broadcast campaigns to customers who opted in

## Dependencies for Evo CRM Hosting

- Postgres 16 with pgvector (included, private network only)
- Redis 7 (included, private network only)
- ClickHouse and RabbitMQ for EvoFlow (included, private network only)
- Evolution API for WhatsApp (included, private network only)
- A Railway bucket (included)

### Deployment Dependencies

- [Evo CRM Community on GitHub](https://github.com/evolution-foundation/evo-crm-community)
- [Evolution Foundation documentation](https://docs.evolutionfoundation.com.br/)
- [Template source on GitHub](https://github.com/two-workspaces/evo-crm)

### Implementation Details

**Create the admin account first.** When every service is green (the first boot takes 5 to 10 minutes while migrations run), open the Frontend service's Railway domain. A fresh install shows a setup page that creates the first account, which becomes the super admin. Until then, anyone who finds the URL could claim it. After that the setup page is closed and there is no public sign-up: you add agents under Settings.

**WhatsApp.** Channels → WhatsApp → Evolution API. The bundled Evolution API is already configured, so you name the channel, click Test Connection, create it and scan the QR code with the phone. The Evolution API has no public domain; only the CRM talks to it.

**AI agents** need a key from a model provider (OpenAI, Anthropic, Gemini, OpenRouter and others). Add it under Settings → AI Credentials; it is stored encrypted with `ENCRYPTION_KEY` from the Core service.

**Email (optional).** Without SMTP, everything works except emails (password resets, invitations by email). To send email, fill in the optional `SMTP_ADDRESS`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_DOMAIN` and `MAILER_SENDER_EMAIL` variables on the Auth service; Auth-Worker, CRM and CRM-Worker read them from there. Railway only allows outbound SMTP on the Pro plan.

**Custom domains.** The Frontend and Gateway each have a domain. If you add your own, update the variables built from them and redeploy: `FRONTEND_URL`, `BACKEND_URL` and `CORS_ORIGINS` on Auth and CRM, the `VITE_*` variables on Frontend, `APP_URL` and `API_URL` on Processor, and `MEDIA_HOST_ALLOWLIST` on Bot-Runtime.

**Security update of 2026-12-31: accept the Gateway and EvoFlow updates.** Deploys from before this date run EvoFlow on Node.js 20.20.2, which has CVE-2026-111497: a crafted Brotli-compressed request can corrupt the server's memory and may let someone run code. EvoFlow unpacks a request before it checks who sent it, and the public Gateway passes `/evoflow` requests on, so no login is needed. Both services build from this repo, so Railway shows an update for each: accept both. The Gateway then answers 415 to request bodies in Brotli or any encoding other than gzip and deflate, and EvoFlow runs on Node.js 22.24.0. No data changes, so there is nothing to back up for this step, and both services can be rolled back from their Deployments tab. If you turned updates off or ejected from the template, copy the change from [this repo](https://github.com/two-workspaces/evo-crm). If you gave EvoFlow its own public domain, remove it: requests there don't pass the Gateway.

**Upgrading to 1.2.0 and ClickHouse 26.3.** Deploys from before December 2026 run Evo 1.1.0 and ClickHouse 25.12, which is end-of-life and has CVE-2026-116366 (remote code execution without a login; here ClickHouse is reachable only on the private network). ClickHouse and EvoFlow build from this repo, so Railway offers them as updates: accept both. The other services are image-sourced: in Settings → Source, change the tag from `1.1.0` to `1.2.0` on Frontend, Auth, Auth-Worker, CRM, CRM-Worker, Core, Processor and Bot-Runtime, then deploy. The Gateway stays on `1.1.0` (there is no 1.2.0 gateway). The CRM migrates itself on boot (it drops the unused `mentions` table). ClickHouse opens existing data as is, but a 26.3 server can't be taken back to 25.12. 1.2.0 also enforces single sign-in at once: signing in again ends your other sessions immediately.

**Upgrading RabbitMQ on an existing deploy.** New deploys get RabbitMQ 4.4.2. If yours was deployed before 2026-11-26, it is on 4.1.8, which gets no more patches; between then and 2026-12-17 it got 4.4.1. RabbitMQ is image-sourced, so Railway shows no update notice for it: open the RabbitMQ service, Settings → Source, set the image to `rabbitmq:4.4.2-alpine` and deploy, then restart the EvoFlow service. The broker here has no volume, so it starts as a new empty node and the jump from 4.1 is safe: EvoFlow declares what it needs again. It reconnects by itself, but only one of its two broker connections comes back, so the restart gives it both. Only if you added a volume to RabbitMQ yourself: go through `rabbitmq:4.2.9-alpine` first, run `rabbitmqctl enable_feature_flag all` on it, then move to 4.4.2. RabbitMQ only supports an upgrade of existing data from 4.1 by way of 4.2.

**Back up these values.** `ENCRYPTION_KEY` on Core encrypts the AI provider keys and `SECRET_KEY_BASE` on Auth signs sessions. Losing the first means re-entering every AI credential; changing the second logs everyone out.

**Resources.** On Railway the stack idled at about 2.5 GB of RAM: the two Rails apps (CRM, Auth) and their Sidekiq workers about 1 GB together, ClickHouse about 380 MB, Processor about 300 MB, EvoFlow about 260 MB, Evolution API about 165 MB, RabbitMQ about 140 MB, Postgres about 100 MB, and the Go services, Redis, Gateway and Frontend under 50 MB each. That is over the Trial plan's limits, so use the Hobby plan or higher.

## Why Deploy Evo CRM on Railway?

Railway is a singular platform to deploy your infrastructure stack. Railway will host your infrastructure so you don't have to deal with configuration, while allowing you to vertically and horizontally scale it.

By deploying Evo CRM on Railway, you are one step closer to supporting a complete full-stack application with minimal burden. Host your servers, databases, AI agents, and more on Railway.
