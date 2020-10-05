```yaml
version: "2"

services:
  client:
    image: d3strukt0r/weleda-webcenter-text-export
    restart: always
    networks:
      - traefik_proxy
    labels:
      - traefik.enable=true

      # Redirect to HTTPS
      - traefik.http.routers.weleda-webcenter-text-export0.entrypoints=http
      - traefik.http.routers.weleda-webcenter-text-export0.rule=Host(`webcenter-text-export.manuele-vaccari.ch`)
      - traefik.http.routers.weleda-webcenter-text-export0.middlewares=to_https

      # Main site
      - traefik.http.routers.weleda-webcenter-text-export.entrypoints=https
      - traefik.http.routers.weleda-webcenter-text-export.rule=Host(`webcenter-text-export.manuele-vaccari.ch`)
      - traefik.http.routers.weleda-webcenter-text-export.tls=true
      - traefik.http.routers.weleda-webcenter-text-export.tls.certresolver=le

networks:
  traefik_proxy:
    external: true
```