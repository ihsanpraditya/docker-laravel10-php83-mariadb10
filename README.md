# Docker Environment for Laravel 10 with PHP 8.3 and MariaDB 10

## Getting Start

1. Edit `.env.sample` with your credential then save it as `.env`.
2. Put your project in a folder named 'laravel', then put at root folder.
3. Run `docker compose up -d`.
4. Configure Laravel to use `DB_HOST=db` and `REDIS_HOST=redis`.

## Tips

**Checking UID/GID**

Simply run command below in your shell:
```bash
id
```

**Rebuild Container**

You need to rebuild your container after every change in docker configuration.

```bash
docker compose down <container_name>
docker compose up -d --build <container_name>
```

**Restarting Container**

If you just change such a variable, and dont change any dependencies then you can just simply restart the container.

```bash
docker compose restart <container_name>
```

## Notes

1. Make UID/GID equal to your UID/GID which used to access the development folder.
2. 'laravel' is the default name which used in `docker-compose.yml`.
3. 'db' and 'redis' are the matching names used in `docker-compose.yml`.
