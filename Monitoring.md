By default, the proxy provides a Flask web interface on port `5000/http` to monitor it. This interface allows you to view processes, their status, configuration, and active connections.

All of these routes require basic authentication. The default credentials are `admin:password`

> [!NOTE]
> Here is the [[API|API]] documentation.
>
> Here is a [python SDK](https://github.com/pyproxytools/pyproxy-sdk-py) to interact with the API.

> [!WARNING]
> This feature is not available in the `slim` version.

## Change the monitoring configuration
You can modify the monitoring system, for example, the port or access password. Here is the associated documentation, depending on your configuration.
1. [[From an .ini file|From-an-ini-file]]
1. [[With command argument|With-command-argument]]
1. [[Environment variables|environment-variables]]