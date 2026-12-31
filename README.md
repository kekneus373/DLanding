# DLanding

DLanding is a static landing page for a collection of self-hosted web services. NGINX serves the page and assets, and separate subdomains proxy to each service backend.

## Configure the service links

The service cards are defined in the `SERVICES` array near the top of [`app.js`](./app.js). Each `href` should be the service subdomain. For example:

```js
{ id: "searxng", name: "Search Engine", hint: "SearXNG", icon: "1F50D", href: "//q.dlanding.dom.local/" },
```

The example subdomains are:

- `node01.dlanding.dom.local` - landing page
- `librenms.dlanding.dom.local`
- `git.dlanding.dom.local`
- `cp.dlanding.dom.local`
- `q.dlanding.dom.local`
- `bin.dlanding.dom.local`
- `draw.dlanding.dom.local`
- `yt.dlanding.dom.local`

Update `SERVICES` and the matching cards in the `<noscript>` fallback when changing the inventory.

## Serve the static page

Clone the site into a directory readable by NGINX:

```sh
sudo git clone https://github.com/kekneus373/DLanding.git /var/www/dlanding
```

## NGINX subdomain example

This example assumes NGINX and the service backends run on the same host. Replace hostnames, certificates, and ports as needed.

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream search_backend {
    server 127.0.0.1:8080;
}

upstream copyparty_backend {
    server 127.0.0.1:3923;
}

upstream invidious_backend {
    server 127.0.0.1:3001;
}

upstream microbin_backend {
    server 127.0.0.1:8082;
}

upstream gitea_backend {
    server 127.0.0.1:3002;
}

upstream librenms_backend {
    server 127.0.0.1:8083;
}

upstream jspaint_backend {
    server 127.0.0.1:8084;
}

server {
    listen 80;
    server_name node01.dlanding.dom.local q.dlanding.dom.local cp.dlanding.dom.local
                yt.dlanding.dom.local bin.dlanding.dom.local git.dlanding.dom.local
                librenms.dlanding.dom.local draw.dlanding.dom.local;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name node01.dlanding.dom.local;
    root /var/www/dlanding;
    index index.html;

    ssl_certificate     /etc/nginx/certs/dlanding.dom.local/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/dlanding.dom.local/privkey.pem;

    location / {
        try_files $uri $uri/ =404;
    }
}

server {
    listen 443 ssl;
    server_name q.dlanding.dom.local;
    include /etc/nginx/snippets/dlanding-ssl.conf;

    location / {
        proxy_pass http://search_backend;
        include proxy_params;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }
}

server {
    listen 443 ssl;
    server_name cp.dlanding.dom.local;
    include /etc/nginx/snippets/dlanding-ssl.conf;

    location / {
        client_max_body_size 1g;
        proxy_pass http://copyparty_backend;
        include proxy_params;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }
}

# Add matching proxy server blocks for yt.dlanding.dom.local,
# bin.dlanding.dom.local, git.dlanding.dom.local,
# librenms.dlanding.dom.local, and draw.dlanding.dom.local.
```

Repeat the proxy pattern for every service subdomain. A service-specific server block should proxy `/` to its upstream; no `/q/`, `/cp/`, or other path prefix is needed. DNS must resolve each subdomain to the NGINX host, and TLS certificates must cover the subdomains in use.

`include proxy_params;` is provided by many Linux NGINX packages. If it is not present, use forwarding headers such as:

```nginx
proxy_set_header Host              $host;
proxy_set_header X-Real-IP         $remote_addr;
proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

## Enable and verify

1. Add DNS records for `node01`, `q`, `cp`, `yt`, `bin`, `git`, `librenms`, and `draw` under `dlanding.dom.local`.
2. Obtain a TLS certificate covering `dlanding.dom.local` and those subdomains.
3. Check the configuration and reload NGINX:

   ```sh
   sudo nginx -t
   sudo systemctl reload nginx
   ```

4. Open `https://node01.dlanding.dom.local/` and confirm every card and fallback link resolves to its subdomain.

## License

Code is licensed under [**MIT**](LICENSE). Assets - under their own, see [1](icons/openmoji/license_icons.txt) and [2](fonts/LICENSE_FONT.txt) for more.
