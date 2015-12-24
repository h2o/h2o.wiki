```yaml
hosts:
  "www.example.com":
    listen:
      port: 80
    paths:
      "/":
        file.dir: /path/to/doc-root

access-log: "| exec sudo -u nobody rotatelogs /path/to/the/access-log.%Y%m%d 86400"
error-log:  "| exec sudo -u nobody rotatelogs /path/to/the/error-log.%Y%m%d 86400"
pid-file:   /path/to/the/pid-file
http2-reprioritize-blocking-assets: ON   # performance tuning option
```