# Docker

## System Properties

```bash
docker system df -v
```

## Compose

```shell
# Running Container within compose with command
docker compose run -it --rm --remove-orphans keycloak export --realm=realmname --file=/imported_readlm.json
```

## Multiplatform Images

```shell
docker buildx create --name multiarch-builder --driver docker-container --use --bootstrap
docker buildx inspect --bootstrap
docker buildx build --platform linux/amd64,linux/arm64 --pull --tag butuzov/toolbox:latest --push .
```
