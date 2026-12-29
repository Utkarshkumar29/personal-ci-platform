# Docker Compose

## 19. Docker Compose: First Redis Service

Docker Compose is a tool for defining and managing application services using a YAML configuration file. It is especially useful when an application needs multiple related containers, such as an API, PostgreSQL, and Redis. Compose can also manage a single service.

### Docker Compose vs individual Docker commands

- `docker run` creates and starts an individual container from an image.
- `docker compose up` reads a Compose configuration and creates/starts the services described in it.
- A Compose file does not itself build an image. It can refer to an existing image with `image:` or define a build using `build:`.
- `docker compose ps` lists the services/containers belonging to the Compose project; it does not create containers.

Check the installed Compose version with:

```bash
docker compose version
```

Here, `compose` is a Docker CLI subcommand and `version` is a subcommand understood by Compose. This differs from `docker --version`, where `--version` is a global Docker CLI option.

### YAML basics

Compose configuration is written in YAML, a human-readable format for structured data. Indentation expresses hierarchy, so use consistent spaces (commonly two spaces per level) and avoid tabs.

Example:

```yaml
services:
  redis:
    image: redis:8-alpine
```

- `services` contains the service definitions.
- `redis` is the service name.
- `image` identifies the image used for the service.
- A dash (`-`) introduces an item in a YAML list, such as the entries under `ports`.

### Our first `compose.yaml`

We created `docker/compose-demo/compose.yaml`:

```yaml
services:
  redis:
    image: redis:8-alpine
    container_name: compose-redis
    ports:
      - "6380:6379"
```

What each field means:

- `services`: begins the list of services managed by this Compose project.
- `redis`: the Compose service name. Other containers on the same Compose network can use this name to reach the service.
- `image: redis:8-alpine`: use the Redis 8 Alpine image. This references an image; it does not build one from the Compose file.
- `container_name: compose-redis`: assigns an explicit container name.
- `ports`: declares port publishing.
- `"6380:6379"`: maps host port `6380` to container port `6379` over TCP. The host port was chosen to avoid colliding with a service already using host port `6379`.

The quotes around the port mapping make it an unambiguous YAML string. The `ports` value is a list, which is why each mapping begins with a dash.

### Validate the Compose file

We ran:

```bash
docker compose config
```

This parses and validates the Compose configuration and displays the resolved configuration. It does not start containers.

The output included a default network named `compose-demo_default`. Compose creates a project-scoped default network when services need one and no custom network configuration overrides it. Services attached to that network can discover each other by service name.

The short port mapping:

```yaml
ports:
  - "6380:6379"
```

was expanded in the resolved output into fields including `target: 6379`, `published: "6380"`, and `protocol: tcp`.

### Start the service and inspect it

We started the service with:

```bash
docker compose up -d
```

- `up` creates and starts the services described by the Compose file. It pulls an image if it is not available locally and needs to be fetched.
- `-d` means detached mode: containers run in the background and the terminal prompt returns.

The output confirmed that Compose created the `compose-demo_default` network and started the `compose-redis` container.

Then we ran:

```bash
docker compose ps
```

This listed the Compose service and showed it was `Up`. The port display `0.0.0.0:6380->6379/tcp` indicated that host IPv4 interfaces were publishing port `6380` to container port `6379`; `[::]:6380` represented the IPv6 binding.

Redis is not an HTTP web server. Opening `http://localhost:6380` in a browser does not provide a normal webpage because Redis speaks its own protocol (RESP), not HTTP. Port publishing makes a service port reachable; it does not turn the service into a website.

### Test Redis from a temporary client container

While the Compose Redis service was running, we ran:

```bash
docker run -it --rm --network compose-demo_default redis:8-alpine redis-cli -h redis
```

Command breakdown:

- `docker run`: creates and starts a container from an image.
- `-it`: keeps standard input open and allocates a terminal for interactive use.
- `--rm`: removes this temporary client container when it exits.
- `--network compose-demo_default`: attaches the temporary container to the same Docker network as the Compose Redis service.
- `redis:8-alpine`: image used for the temporary client container.
- `redis-cli`: command run inside that container; it is the Redis command-line client.
- `-h redis`: tells the client to connect to the hostname `redis`, which Docker's network DNS resolves to the Compose service named `redis`.

The client was not starting a second Redis server. It was a separate container running the Redis client program and connecting to the Redis server in `compose-redis`.

Inside the Redis prompt, we ran:

```text
PING
SET project "personal-ci-platform"
GET project
```

The responses were:

```text
PONG
OK
"personal-ci-platform"
```

`PONG` confirmed that a Redis server responded. The `--network` setting and the `redis` service hostname identify the intended Compose service endpoint. To independently inspect network membership while the temporary client is still running, use:

```bash
docker network inspect compose-demo_default
```

Look under `Containers` for the Compose Redis container and the temporary client container. The temporary client disappears from the network after it exits because it was started with `--rm`.

### What this Compose exercise demonstrated

1. A Compose YAML file describes the desired service configuration.
2. `docker compose up -d` creates/starts the service and its project network; it does not build an image in this example.
3. `docker compose ps` checks the status of the Compose-managed service.
4. A separate client container can join the Compose network and reach Redis by service name.
5. Redis commands `PING`, `SET`, and `GET` tested connectivity and basic key-value operations.

---

## Progress (Docker Compose)

- [x] Learned why Docker Compose is useful for managing related services.
- [x] Learned basic YAML structure and indentation.
- [x] Created a Compose file defining a Redis service.
- [x] Validated the file with `docker compose config`.
- [x] Started Redis with `docker compose up -d`.
- [x] Checked the service with `docker compose ps`.
- [x] Connected a temporary Redis CLI container to the Compose network.
- [x] Tested Redis using `PING`, `SET`, and `GET`.
