A header customization system is available.
By default, the list of custom headers is defined in the "config/custom_header.json" file.

Here is an example of a `json` file :
```json
{
    "https://example.com": {
      "X-Custom-Header": "HeaderValue",
      "X-Another-Header": "AnotherValue"
    },
    "https://example2.com": {
      "X-Different-Header": "DifferentValue"
    }
  }
```

> [!WARNING]
> This feature is not available in the `slim` version.

## Change the file path
You can change the path to the files containing authorized IP addresses. Here is the associated documentation, depending on your configuration.
1. [[From an .ini file|From-an-ini-file]]
1. [[With command argument|With-command-argument]]
1. [[Environment variables|environment-variables]]

## Disable IP address filtering
The IP address filtering system is activated as soon as the file is present. Simply do not create the authorized IP file.
