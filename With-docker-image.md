# 📦 Installation with Docker CLI

## Latest version
For a containerized deployment to the latest stable version using Docker, execute the following commands:

```bash
docker pull ghcr.io/6c656c65/pyproxy:latest
docker run -d ghcr.io/6c656c65/pyproxy:latest
```

## Other version
To get a version other than the latest one :

```
docker pull ghcr.io/6c656c65/pyproxy:1.2.0
docker run -d ghcr.io/6c656c65/pyproxy:1.2.0
```

## After
After fetching the sources, you can configure the proxy
1. [[From an .ini file|From-an-ini-file]]
1. [[With command argument|With-command-argument]]
1. [[Environment variables|environment-variables]]
1. [[CA certificates|CA-certificates]]

# 📦 Installation with Docker Compose

If you prefer to use **Docker Compose** for easier management of multi-container setups, you can define the `pyproxy` service in a `docker-compose.yml` file. This will allow you to manage and configure the containerized proxy application easily.

An example `docker-compose.yml` to configure the latest version of `pyproxy` is available at the root of the project

Note: Environment variables should be formatted as `PYPROXY_<CLI_ARGUMENT>` where the CLI argument is in uppercase and hyphens (`-`) are replaced by underscores (`_`).

With this `docker-compose.yml` file, you can start the containerized `pyproxy` service by running:

```bash
docker-compose up -d
```
