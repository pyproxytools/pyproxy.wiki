You can customize the console log output format by configuring the console_format option in the [Logging] section of your `.ini` configuration file.

> [!NOTE]
> The console_format option controls how log messages appear in the console.
> You can include fields such as `%(asctime)s`, `%(levelname)s`, and `%(message)s`.
> Colors will be applied automatically even if you don’t include color codes explicitly.
> [Here is the list](https://docs.python.org/3/library/logging.html#logrecord-attributes) of possible variables to use

## Log format configuration example
`config.ini`:
```
[Logging]
console_format = %(log_color)s%(asctime)s - %(levelname)s - %(message)s
datefmt = %d/%m/%Y %H:%M:%S
```

This configuration will output logs with timestamps, log levels, and messages, colored according to the log level.

## JSON format example
`config.ini`:
```
[Logging]
console_format = {"time": "%(asctime)s", "level": "%(levelname)s", "message": "%(message)s"}
datefmt = %Y-%m-%dT%H:%M:%S
```