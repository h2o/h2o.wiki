In a single page app, routing is handled by the application rather than by the server. Typically, requests need to be rewritten to serve a single file for many paths.

For example, an application may want the server to respond to `example.com/login`, `example.com/settings`, and `example.com` with the same `/index.html`.

A simple configuration to achieve this may look like this.
```conf
paths:
  /:
    file.dir: /var/www/html

    # If the file was not an exact match in the directory tree, serve this instead
    file.file: /var/www/html/index.html
```

The result is that requests such as CSS (`example.com/css/style.css`) and JS (`example.com/js/app.js`) will match a file path in the directory, and will be served. Requests such as `example.com/login` will not match a path, and `index.html` will be served instead.