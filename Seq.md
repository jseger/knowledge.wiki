## Getting Started

Create a docker-compose.yaml file.

`SEQ_API_LISTENURIS` allows you to change the ports that the application uses.

```yaml
version: '3.4'

services:
  seq:
    image: datalust/seq
    environment:
      - ACCEPT_EULA=Y
      - SEQ_FIRSTRUN_ADMINUSERNAME=admin
      - SEQ_FIRSTRUN_ADMINPASSWORDHASH=
      - SEQ_API_LISTENURIS=http://localhost:8500
    volumes:
      - /apps/volumes/seq/
    ports:
      - 8500:8500
      - 5341:5341
    networks:
      - proxynet
    
networks:
  proxynet:
    name: custom_network
```

