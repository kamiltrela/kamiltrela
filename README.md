### Hi, I'm Kamil 👋

I build and run full-stack apps end to end: the front end, the API, the database, and the Linux server, CI/CD and monitoring underneath. Before this I spent three and a half years in AppOps at First National Financial, diagnosing production issues across Azure, SQL Server, Stripe and Mailgun. That's why everything I build ships with health checks, logs and a status page.

Open to **full-stack, backend, SRE, DevOps and application support** roles · Mississauga, ON

**[kamiltrela.com](https://kamiltrela.com)** · [LinkedIn](https://www.linkedin.com/in/kamil-trela) · [CV](https://kamiltrela.com/cv.pdf)

### What I've built

Everything below is live and runs on one VPS that I set up and operate myself.

| Project | What it shows | Stack |
|---|---|---|
| **[Helpdesk](https://github.com/kamiltrela/helpdesk)** · [live demo](https://helpdesk.kamiltrela.com) | Ticket queues, roles, SLA timers that pause while waiting on the customer, and a full audit log. One-click demo logins. | C#, ASP.NET Core 10, EF Core, SQLite, Angular |
| **[Uptime monitor](https://github.com/kamiltrela/uptime-monitor)** · [live](https://status.kamiltrela.com) | Checks every service, opens and resolves incidents automatically, and shows a public status page with 90-day history. | Next.js, TypeScript, Node worker, Postgres |
| **[Log explorer](https://github.com/kamiltrela/log-explorer)** · [live](https://logs.kamiltrela.com) | Live, full-text-searchable logs from every container on the server, with IP addresses masked before storage. | Node, Fastify, SQLite FTS5, React |
| **[Infrastructure](https://github.com/kamiltrela/vps-infrastructure)** · [Grafana](https://grafana.kamiltrela.com) | Hardened Ubuntu server rebuilt with one Ansible command, Caddy with automatic HTTPS, and Prometheus/Grafana monitoring. | Ansible, Docker, Caddy, Prometheus, Grafana |
| **[Portfolio](https://github.com/kamiltrela/portfolio)** · [live](https://kamiltrela.com) | Case studies for each project, with Playwright smoke tests that run before every deploy. | Next.js 16, React, TypeScript, Tailwind |

Every repo deploys the same way: GitHub Actions runs the tests and builds an image, pushes it to GHCR, deploys over SSH as a restricted user, then checks the health endpoint.

### Tools I use

- **Languages:** TypeScript, JavaScript, C#, SQL (T-SQL, PostgreSQL, SQLite), Bash
- **Front end:** React, Next.js, Angular, Tailwind CSS
- **Back end:** ASP.NET Core, Node.js, Fastify, EF Core
- **Ops:** Linux (Ubuntu), Docker, Ansible, Caddy, GitHub Actions, Prometheus, Grafana, Azure
- **Support:** Zendesk, Intercom, Jira, Stripe, Mailgun
