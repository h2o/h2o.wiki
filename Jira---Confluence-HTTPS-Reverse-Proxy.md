Assumes use of [Certbot](https://certbot.eff.org/) via cron task to stop & restart h2o as needed.

```
user: http
access-log: /var/log/h2o/access-log
error-log: /var/log/h2o/error-log
http2-reprioritize-blocking-assets: ON
http2-casper: ON
http2-idle-timeout: 300
http2-max-concurrent-requests-per-connection: 256
http2-latency-optimization-min-rtt: 120
compress: ON
http1-request-timeout: 300
proxy.timeout.io: 300000
proxy.preserve-host: ON

# TLS/SSL Session Cache (comment section-out, if not required for your use)
ssl-session-resumption:
    mode: all
    cache-store: memcached
    ticket-store: memcached
    cache-memcached-num-threads: 8
    memcached:
        host: MEMCACHEDBHOST
        port: 11211

hosts:
  "WEBSERVER:80":
    listen:
      port: 80
    paths:
      "/":
        redirect: WEBSERVER:443
  "WEBSERVER:443":
    listen:
      port: 443
      ssl:
        certificate-file: /etc/letsencrypt/live/WEBSERVER/fullchain.pem
        key-file: /etc/letsencrypt/live/WEBSERVER/privkey.pem
    paths:
      "/jira":
        proxy.reverse.url: http://192.0.2.5:8080/jira
      "/confluence":
        proxy.reverse.url: http://192.0.2.6:8090/confluence
      "/server-info.action":
        proxy.reverse.url: http://192.0.2.6:8090/confluence/server-info.action
      "/synchrony":
        proxy.reverse.url: http://192.0.2.6:8091/synchrony
      "/":
        file.dir: /var/www
```