# Security policy

## Supported versions

Only the latest release gets security fixes. Please update to it and check the problem still happens before you report it.

## Reporting a vulnerability

Please **don't open a public issue** for a security problem.

Report it privately through GitHub instead: open the [Security tab](https://github.com/slinky34/lookout/security) and click **Report a vulnerability** (or go straight to <https://github.com/slinky34/lookout/security/advisories/new>). Please include:

- what's affected and what an attacker could do with it
- steps to reproduce, or a proof of concept
- the version you tested, and how you run it (Docker Compose, Portainer, etc.)

Lookout is a one-person hobby project, so there's no bug bounty and no guaranteed response time, but I'll look at every report and reply as soon as I can. Once a fix is released I'm happy to credit you in the changelog if you'd like.

## Running it safely

- Set `LOOKOUT_PASSWORD`, and don't forward port 18099 to the internet. See **Keep it private** in the README for the full list.
- Access to the Docker socket is effectively root on that machine, and `:ro` doesn't change that. For a truly read-only view, use the socket proxy described in the README.
- Use a Portainer access token for a user with only the rights Lookout needs, and keep `config.yaml` and the data folder private, since they hold tokens and webhook URLs.
