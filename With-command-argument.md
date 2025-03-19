You can launch the proxy directly and configure it with the following arguments:

| Argument | Short | Description | Default Value |
|----------|-------|-------------|---------------|
| `--version` | `-v` | Show version information | N/A |
| `--debug` | | Enable debug logging | `False` |
| `--host` | `-H` | IP address to listen on | `0.0.0.0` |
| `--port` | `-P` | Port to listen on | `8080` |
| `--config-file` | `-f` | Path to `config.ini` file | `./config.ini` |
| `--access-log` | | Path to the access log file | `logs/access.log` |
| `--block-log` | | Path to the block log file | `logs/block.log` |
| `--html-403` | | Path to the custom 403 Forbidden HTML page | `assets/403.html` |
| `--no-filter` | | Disable URL and domain filtering | `False` |
| `--no-logging-access` | | Disable access logging | `False` |
| `--no-logging-block` | | Disable block logging | `False` |
| `--ssl-inspect` | | Enable SSL inspection | `False` |

## Example
### With source
Example of a launch with SSL inspection for HTTPS requests
```bash
python3 pyproxy.py --ssl-inspect
```
Note : for SSL inspection, you must configure a certificate authority to generate SSL certificates.

### With Docker image
Example of a launch with SSL inspection for HTTPS requests
```bash
docker run -d ghcr.io/6c656c65/pyproxy:latest --ssl-inspect
```
Note : for SSL inspection, you must configure a certificate authority to generate SSL certificates.

## With configuration file
You can configure the proxy using a [[configuration file|From-an-ini-file]] instead of arguments.