

# DNS Server Manager

Administre el servidor DNS (Bind9) mediante REST API

## Instalación

Ejecute el contenedor

```shell
docker run -it --name dns-server \
      -p 53:53/tcp \
      -p 53:53/udp \
      -p 127.0.0.1:953:953/tcp \
      -p 5555:5555 \
      -v $(pwd)/temp/data:/data \
      anantadwi13/dns-server-manager
```

## Uso

Después de ejecutar el contenedor, abra la especificación de la API en `http://{host}:5555/docs`
