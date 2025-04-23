By default, proxies don't decrypt passing HTTPS requests; they simply forward them. To enable SSL decryption, you must first give it a CA so it can generate certificates for each site.
Either you can import your own CA or you can generate it with [[this documentation|CA-certificates]].

> [!WARNING]
> Please note: It is not recommended to use a self-signed CA for production. Clients must trust the CA used.

## Change the file path
You can change the path to the CA's key and certificate files. Here's the associated documentation, depending on your configuration.
By default, the paths are `certs/ca/key.pem` and `certs/ca/cert.pem`
1. [[From an .ini file|From-an-ini-file]]
1. [[With command argument|With-command-argument]]
1. [[Environment variables|environment-variables]]