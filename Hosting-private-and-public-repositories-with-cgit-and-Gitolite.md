# Enabling private repositories with cgit and Gitolite

It is possible to integrate *h2o*, *cgit* and *Gitolite* in a way to
setup a fully-fledged<sup>1</sup> Git repository hosting service on your
own server.

The ingredients:

* [h2o](http://h2o.examp1e.net/) is the high-performance, programmable
webserver (via [mruby](http://mruby.org/))
* [cgit](https://git.zx2c4.com/cgit/about/) is the (read-only) web
frontend of all repos.
* [Gitolite](https://gitolite.com/gitolite/index.html) enables the
hosting of Git repos on your own server with full access control.

Using the features of all three services combined, you can easily setup
self-hosted, reliable Git hosting with flexible user control and a web
interface.

The core idea for the www frontend is that a mruby handler in the h2o
daemon checks from Gitolite if the selected repo is accessible for
everyone, if not, it checks if a .htpasswd file exists in the repo. [HTTP
Basic Authentication](https://tools.ietf.org/html/rfc2617) will follow
up based on the rules in this file.

Note that there is a difference between the access control by Gitolite
(SSH key based access for terminal interface) and the Basic Auth from
*h2o*. Overall, there are now three ways to access each registered
repository:

1. read : *git pull* (ssh)
2. write : *git push* (ssh)
3. view & read : access and download via *cgit* (www-browser)

Any of those aspects can have two states (yes/no) for either everyone
(@all) or dedicated users of each repository. Well, this is not fully
true, there is one intentional constraint: If Gitolite allows for all,
cgit will follow and show the repo unrestricted. It is also possible to
define different users in *.htpasswd* and in Gitolite. All in all, many
different possible access/restriction states exist dependent on the
number of repos and users.

It comes without saying that usage of HTTP Basic Auth requires TLS to be
secure.

<sup>1</sup>*Well, at least when you are open to [communicate with your
peers by email](https://git-send-email.io/) and if your ego can do well
without Github stars.*


---

*h2o.conf*:
```
user: www-data
hosts:
  "www.example.com:80":
    listen: 80
    paths:
      /:
        redirect: 
          status: 301
          url:    https://example.com/
  "www.example.com:443":
    listen:
      port: 443
      ssl:
        certificate-file: /etc/letsencrypt/live/example.com/fullchain.pem
        key-file: /etc/letsencrypt/live/example.com/privkey.pem
        minimum-version: TLSv1.2
        cipher-preference: server
        cipher-suite: "ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256"
        # Oldest compatible clients: Firefox 27, Chrome 30, IE 11 on Windows 7, Edge, Opera 17, Safari 9, Android 5.0, and Java 8
        # see: https://wiki.mozilla.org/Security/Server_Side_TLS
    paths:
      "/cgit":
        mruby.handler: |
            lambda do |env|
                if /^\/?(cgit.cgi)?\/?(cgit.png|cgit.css)?$/.match(env["PATH_INFO"])
                    return [399, {}, []]
                else
                    repo = /\/cgit.cgi\/(?<repo>[\p{Alnum}_-]+)\/?/.match(env["PATH_INFO"])[:repo]
                    if /DENIED/.match(`sudo -u git /home/git/bin/gitolite access "#{repo}" @all`)
                        if File.file?("/home/git/repositories/#{repo}.git/.htpasswd")
                              require "htpasswd.rb"
                              Htpasswd.new("/home/git/repositories/#{repo}.git/.htpasswd", "#{repo}").call(env)
                        else 
                            return [403, {'content-type' => 'text/plain'}, ["access forbidden\n"]]
                        end
                    else
                        return [399, {}, []]
                    end
                end
            end
        file.dir: /var/www/cgit
        file.index: ["cgit.cgi"]
        file.custom-handler:
          extension:  .cgi
          fastcgi.spawn: "exec /usr/local/share/h2o/fastcgi-cgi"
          setenv:
            SCRIPT_FILENAME: /var/www/cgit/cgit.cgi

access-log: /var/log/h2o/access.log
error-log: /var/log/h2o/error.log
pid-file: /var/run/h2o.pid
http2-reprioritize-blocking-assets: ON # performance tuning option
```