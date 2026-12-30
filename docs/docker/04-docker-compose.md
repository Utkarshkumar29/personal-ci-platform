# Docker Compose: PostgreSQL and Persistent Volumes

This section extends the Docker Compose exercise by adding PostgreSQL to the existing Redis service and configuring persistent storage for PostgreSQL.

## 1. Add PostgreSQL to the Compose project

We used the official PostgreSQL image `postgres:15.20-trixie`.

```yaml
postgres:
  image: postgres:15.20-trixie
  container_name: compose-postgres
  ports:
    - "5432:5432"
  environment:
    POSTGRES_USER: appuser
    POSTGRES_PASSWORD: devpassword
    POSTGRES_DB: appdb
```

- `POSTGRES_USER` sets the initial database superuser name.
- `POSTGRES_PASSWORD` sets that user's password. The image requires a password by default unless an alternative authentication configuration is explicitly selected.
- `POSTGRES_DB` sets the initial database name.
- Host port `5432` maps to container port `5432`.

## 2. Validate and start the services

```bash
docker compose config
docker compose up -d
docker compose ps
```

`docker compose config` validates and displays the resolved configuration; it does not start containers.

In `docker compose up -d`, `up` creates and starts the services, while `-d` means detached mode: the containers run in the background and the terminal prompt returns.

## 3. Connect to PostgreSQL

We connected using PostgreSQL's command-line client, `psql`, inside the running container:

```bash
docker exec -it compose-postgres psql -U appuser -d appdb
```

- `docker exec` runs a command inside an existing container.
- `-i` keeps standard input open; `-t` allocates a terminal.
- `compose-postgres` is the container name.
- `psql` is PostgreSQL's command-line client.
- `-U appuser` selects the database user.
- `-d appdb` selects the database.

Inside `psql`, we verified the connection:

```sql
SELECT current_user, current_database();
```

Exit `psql` with `\q`.

## 4. Find the correct PostgreSQL data directory

A container can be removed and recreated. Data stored only in its writable container layer does not automatically survive container removal. Database files need persistent storage whose lifecycle is independent of the container.

The official PostgreSQL Docker image documentation identifies the data directory in its `PGDATA` section:

- PostgreSQL 17 and earlier use `/var/lib/postgresql/data`.
- PostgreSQL 18 and newer use a version-specific data directory, such as `/var/lib/postgresql/18/docker`, and have a changed volume layout.

This project uses `postgres:15.20-trixie`, so the correct mount target is:

```text
/var/lib/postgresql/data
```

Reference: [Official PostgreSQL Docker image documentation](https://hub.docker.com/_/postgres), especially the `PGDATA` section.

## 5. Configure a named volume in Compose

The PostgreSQL service includes this mount:

```yaml
services:
  postgres:
    image: postgres:15.20-trixie
    container_name: compose-postgres
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: devpassword
      POSTGRES_DB: appdb
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

There are two related parts:

- `postgres_data` under the service's `volumes` list is the **source**: the named Docker volume to attach.
- `/var/lib/postgresql/data` is the **target**: the directory inside the PostgreSQL container where database files are stored.
- The top-level `volumes: postgres_data:` declaration tells Compose that this project uses a named volume called `postgres_data`.

Compose prefixes the project name to the actual Docker volume name. With project name `compose-demo`, the resolved volume name was:

```text
compose-demo_postgres_data
```

The resolved `docker compose config` output showed `source: postgres_data`, `target: /var/lib/postgresql/data`, and the top-level volume name `compose-demo_postgres_data`.

## 6. Verify the volume

```bash
docker volume ls
docker volume inspect compose-demo_postgres_data
```

`docker volume ls` lists Docker volumes. `docker volume inspect` displays details about the selected volume.

To verify the container's mount configuration:

```bash
docker inspect compose-postgres
```

Look for the `Mounts` section. It should show the named volume mounted at `/var/lib/postgresql/data`.

## 7. Test persistence by recreating the container

We tested actual database data rather than relying only on the volume configuration.

Connect to PostgreSQL:

```bash
docker exec -it compose-postgres psql -U appuser -d appdb
```

Create a table and insert a test row:

```sql
CREATE TABLE volume_test (
    id SERIAL PRIMARY KEY,
    message TEXT
);

INSERT INTO volume_test (message)
VALUES ('My data should survive container recreation');

SELECT * FROM volume_test;
```

The query returned the inserted row. Exit `psql` with `\q`.

Remove the Compose containers and network:

```bash
docker compose down
```

**Important:** We deliberately did not use `-v`. By default, `docker compose down` does not remove named volumes.

Start the services again:

```bash
docker compose up -d
```

Reconnect and query the table:

```bash
docker exec -it compose-postgres psql -U appuser -d appdb
```

```sql
SELECT * FROM volume_test;
```

The original row was still present after the PostgreSQL container had been removed and recreated.

### What this experiment proved

1. PostgreSQL wrote its database data to the mounted volume.
2. `docker compose down` removed the container but retained the named volume.
3. `docker compose up -d` created a new container and attached the existing named volume.
4. The table and row survived container recreation.

**Key distinction:** Containers are replaceable. A named volume has an independent lifecycle and can preserve data across container recreation.

### Volume cleanup warning

- `docker compose down` removes Compose containers and the network but keeps named volumes by default.
- `docker compose down -v` also removes the Compose project's declared named volumes and attached anonymous volumes.
- Removing a volume deletes the data stored in it. Do not use `-v` when you intend to preserve the database.

## Progress (Docker Compose)

- [x] Added PostgreSQL alongside Redis in the Compose project.
- [x] Configured PostgreSQL initialization environment variables.
- [x] Connected to PostgreSQL using `psql`.
- [x] Configured a named volume for PostgreSQL data.
- [x] Validated the volume mapping with `docker compose config`.
- [x] Created a test table and inserted a row.
- [x] Recreated the PostgreSQL container without deleting the named volume.
- [x] Verified that the database record survived container recreation.
