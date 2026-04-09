# Welcome to {{ app.name }}

Hi {{ customer.name }} — welcome to Snip Enterprise.

**Your channel:** {{ channel.name }}

Snip is a self-hosted URL shortener with click analytics. Create short links, track clicks, and view analytics dashboards across your organization.

## Features

- **Link shortening** — create short URLs with custom slugs and optional expiry
- **Click analytics** — per-link stats with click counts, time series, and top referrers
- **High availability** — backed by PostgreSQL and Redis, designed for production

## Install

Select an installation method from the sidebar:

- **Helm** — install into an existing Kubernetes cluster
- **Embedded Cluster** — install on a bare VM (no Kubernetes required)

## Support

- **Helm installs:** Navigate to the **Support** page in the Snip app and click **Generate Support Bundle**.
- **Embedded Cluster installs:** Log in to the admin console at `https://<vm-ip>:30080` and use the **Troubleshoot** section to generate a bundle.

Contact: support@alexparker.info
