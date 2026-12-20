# Alerta

Alerta is a monitoring tool that consolidates alerts from many sources into a
single, de-duplicated view.

| Repository | What it is |
|---|---|
| [alerta](https://github.com/alerta/alerta) | API server |
| [alerta-webui](https://github.com/alerta/alerta-webui) | Web UI |
| [docker-alerta](https://github.com/alerta/docker-alerta) | Docker image with the server and web UI |
| [python-alerta-client](https://github.com/alerta/python-alerta-client) | Command-line client and Python SDK |
| [alerta-contrib](https://github.com/alerta/alerta-contrib) | Plugins and integrations |

Documentation: https://docs.alerta.io

## Project status

Alerta is maintained by one person in their spare time, so the quickest way to
get something fixed is to send the fix.

- **Bug or feature:** open an issue *and* a pull request that fixes it, and
  I'll review and merge it. A focused PR with a test moves fast; an issue on its
  own may wait a long time.
- **Security:** never in a public issue or PR. Report privately through GitHub
  (Security → Report a vulnerability) or to security@alerta.io. These are
  handled first.
- **Releases:** fixes ship in patch releases of the latest version of each
  component (server 9.x, web UI 8.x).
- **Integrations** with third-party products are best published as your own
  package.
