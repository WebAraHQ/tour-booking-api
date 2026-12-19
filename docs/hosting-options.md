# Hosting options — review draft

**Status:** Comparison only. No provider, account, plan, repository authorization, domain, or deployment has been selected or created.

This API uses Node.js and stores tours, departures, and bookings in memory. It is a useful portfolio demo, but a restart clears bookings. Before production use, it needs durable storage and access controls; the prices below cover only a small web service and do not include that work, a production database, taxes, overages, or a domain.

Prices were checked against provider pages on 19 December 2026. They are USD estimates; confirm the selected region, resource size, billing terms, and current price before authorizing a service.

| Option | Small service cost | Fit for this API | Account and repository considerations |
|---|---:|---|---|
| Render | Free for a demo; free web services sleep after 15 minutes without traffic. Always-on service starts at $7/month for 0.5 CPU and 512 MB. | Simple Node/Docker service with HTTPS and a public URL. The free instance can be slow on the first request after sleeping. A database is a separate charge. | The service belongs to the Render workspace that creates it. Connecting a private repo requires installing Render's GitHub App and granting repository access. Hobby workspaces have one member; Pro is a separate $25/month workspace fee. |
| Railway | Hobby is a $5/month minimum usage commitment and includes $5 of usage; usage above that is extra. Pro is $20/month minimum usage with $20 included. | Long-running Node service; usage pricing depends on running CPU, memory, storage, and network. A volume or database is separate from application compute. | The Hobby workspace is for one developer; Pro includes team seats. Link the company GitHub account and grant access only to the required repository. Service variables and usage are managed in Railway. |
| DigitalOcean App Platform | A small shared container starts at $5/month (1 shared vCPU, 512 MiB, 50 GiB transfer). Static hosting is free, but this API needs a running container. | Managed deploy from GitHub or a container image. A database is an additional resource; the listed $5 is only the app container. | The app and billing belong to the DigitalOcean team that creates it. App Platform requires Owner or Maintainer access to the GitHub repository. Review that repository role and revoke provider access if the service is retired. |

## Project requirements before production

- Replace the in-memory store with a durable database and decide backup and restore requirements.
- Add authentication and authorization for creating, viewing, and cancelling bookings. The current sample endpoints do not require a customer account.
- Decide who owns the provider account, billing method, domain, and GitHub integration. Keep them under a WebAraHQ-controlled team, with at least two company administrators.
- Limit GitHub integration to the required repository where the provider allows it. Keep secrets in provider environment settings, not in Git.
- Set a monthly spending limit and decide who reviews invoices, logs, uptime, and backups.
- Confirm the deployment region, data location, retention, and any privacy obligations before handling real customer data.

No selection or deployment is included in this comparison. The company owner should approve the provider, recurring cost, repository access, and data plan before anything is created.

## Provider references

- [Render Node.js hosting and pricing](https://render.com/hosting/nodejs)
- [Render Git provider and repository access](https://render.com/docs/git-provider)
- [Railway pricing](https://railway.com/pricing)
- [Railway billing and usage](https://docs.railway.com/pricing/understanding-your-bill)
- [Railway GitHub service source and persistent storage](https://docs.railway.com/services)
- [DigitalOcean App Platform pricing](https://www.digitalocean.com/pricing/app-platform)
- [DigitalOcean source repository and access requirements](https://docs.digitalocean.com/products/app-platform/how-to/create-apps/)
