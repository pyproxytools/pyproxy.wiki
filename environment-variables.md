You can configure the proxy using environment variables instead of command-line arguments. The environment variable names follow the pattern `PYPROXY_<CLI_ARGUMENT>`, where the argument is in uppercase and hyphens (`-`) are replaced by underscores (`_`).

Argument | Environment Variable | Description | Default Value | Slim version
-- | -- | -- | -- | --
--version | PYPROXY_VERSION | Show version information | N/A |  
--debug | PYPROXY_DEBUG | Enable debug logging | False |  
--host | PYPROXY_HOST | IP address to listen on | 0.0.0.0 |  
--port | PYPROXY_PORT | Port to listen on | 8080 |  
--config-file | PYPROXY_CONFIG_FILE | Path to config.ini file | ./config.ini |  
--access-log | PYPROXY_ACCESS_LOG | Path to the access log file | logs/access.log |  
--block-log | PYPROXY_BLOCK_LOG | Path to the block log file | logs/block.log |  
--html-403 | PYPROXY_HTML_403 | Path to the custom 403 Forbidden HTML page | assets/403.html |  
--filter-mode | PYPROXY_FILTER_MODE | Disable URL and domain filtering | False |  
--no-filter | PYPROXY_NO_FILTER | Filter list mode (local or http) | local |  
--blocked-sites | PYPROXY_BLOCKED_SITES | Path to the text file containing the list of sites to block | config/blocked_sites.txt |  
--blocked-url | PYPROXY_BLOCKED_URL | Path to the text file containing the list of URLs to block | config/blocked_url.txt |  
--shortcuts | PYPROXY_SHORTCUTS | Path to the text file containing the list of shortcuts | config/shortcuts.txt | not included
--custom-header | PYPROXY_CUSTOM_HEADER | Path to the json file containing the list of custom headers | config/custom_header.json | not included
--no-logging-access | PYPROXY_NO_LOGGING_ACCESS | Disable access logging | False |  
--no-logging-block | PYPROXY_NO_LOGGING_BLOCK | Disable block logging | False |  
--ssl-inspect | PYPROXY_SSL_INSPECT | Enable SSL inspection | False |  
--inspect-ca-cert | PYPROXY_INSPECT_CA_CERT | Path to the CA certificate | certs/ca/cert.pem |  
--inspect-ca-key | PYPROXY_INSPECT_CA_KEY | Path to the CA key | certs/ca/key.pem |  
--inspect-certs-folder | PYPROXY_INSPECT_CERTS_FOLDER | Path to the generated certificates folder | certs/ |  
--cancel-inspect | PYPROXY_CANCEL_INSPECT | Path to the text file containing the list of URLs without SSL inspection | config/cancel_inspect.txt |  
--flask-port | PYPROXY_FLASK_PORT | Port to listen on for the monitoring interface | 5000 | not included
--flask-pass | PYPROXY_FLASK_PASS | Default password to Flask interface | password | not included

## Example Usage with Docker Compose
To configure `pyproxy` with Docker Compose and set environment variables, you can add the following to your `docker-compose.yml` file:

```
services:
  pyproxy:
    image: ghcr.io/6c656c65/pyproxy:latest
    environment:
      PYPROXY_HOST: 0.0.0.0
      PYPROXY_PORT: 8080
      PYPROXY_SSL_INSPECT: "True"
      PYPROXY_FLASK_PORT: 5000
      PYPROXY_DEBUG: "True"
```