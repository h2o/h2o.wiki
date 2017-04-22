**Add to _hosts_ section**
```
"git.example.com:80":
  listen:
    port: 80
  paths:
    "/":
      redirect: https://git.example.com/
"git.example.com:443":
    listen:
      port: 443
      ssl:
        certificate-file: /etc/letsencrypt/live/git.example.com/fullchain.pem
        key-file: /etc/letsencrypt/live/git.example.com/privkey.pem
        # Optional: force strong ciphers
        <<: !file /etc/h2o/default_ssl.conf
    header.add: "X-UA-Compatible: IE=Edge"
    header.add: "Strict-Transport-Security: max-age=31536000"
    paths:
      "/":
        proxy.reverse.url: http://[unix:/var/opt/gitlab/gitlab-workhorse/socket]
        proxy.preserve-host: ON
```

`/etc/h2o/default_ssl.conf`
```
cipher-suite: ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384
cipher-preference: server
```