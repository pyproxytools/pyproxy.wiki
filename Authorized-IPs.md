You can define a list of subnets that are allowed to use the proxy

> [!WARNING]
> Please note: To reload the list of allowed IP addresses, you must restart the proxy

By default, the list of authorized subnets is defined in the file “config/authorized_ips.txt”.

Here is an example of a `txt` file :
```json
0.0.0.0/0
127.0.0.1/8
10.0.0.1/32
```

## Change the file path
You can change the path to the files containing authorized IP addresses. Here is the associated documentation, depending on your configuration.
1. [[From an .ini file|From-an-ini-file]]
1. [[With command argument|With-command-argument]]
1. [[Environment variables|environment-variables]]

## Disable IP address filtering
The IP address filtering system is activated as soon as the file is present. Simply do not create the authorized IP file.
