## Getting Started

Using docker compose, create a running container.

This compose file maps the `default.conf` file from the container to the `default.conf` file located in a `/conf` folder on the host.

docker-compose.yaml

```yaml
version: '3.4'

services:
  web: 
    image: nginx
    ports: 
      - "80:80"
    volumes:
      - ./conf:/etc/nginx/conf.d/

networks:
  proxynet:
    name: custom_network
```

Create a `default.conf` file on the host.

```js

server {
    listen       80;
    listen  [::]:80;
    server_name  localhost;

    #access_log  /var/log/nginx/host.access.log  main;

    location / {
        root   /usr/share/nginx/html;
        index  index.html index.htm;
    }

    location /api/ {
        return 200 'API Coming Soon';
        add_header Content-Type text/plain;
    }

    #error_page  404              /404.html;

    # redirect server error pages to the static page /50x.html
    #
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }
}


```

Then run:
`docker compose up`



