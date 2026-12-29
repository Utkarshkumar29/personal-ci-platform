# Docker Storage and Networking

## 11. Bind Mounts

A bind mount makes an existing host file or directory accessible inside a container. Both the host and container see the same underlying files.

### Mount a project directory

From the Ubuntu WSL terminal, inside the project directory:

```bash
cd ~/projects/personal-ci-platform
docker run --rm -it -v "$(pwd):/app" ubuntu bash
```

The `-v` syntax for a bind mount is:

```text
-v HOST_PATH:CONTAINER_PATH
```

- `$(pwd)` runs the `pwd` command and substitutes the current directory path.
- `/app` is the directory path inside the container.
- `--rm` removes the temporary container when it exits. Files in the bind-mounted host directory remain.

Inside the container, `ls -la /app` showed the project files, including `README.md`, `docs/`, and `host-file.txt`.

We then created a file inside the container:

```bash
touch /app/container-file.txt
```

After exiting the container, `container-file.txt` was visible in the Ubuntu project directory. This demonstrated that bind mounts share files in both directions.

### Bind mounts vs container writable layer

- A file created in the container's ordinary filesystem belongs to that container's writable layer.
- A file created inside a bind-mounted directory is actually stored in the host directory.
- Removing the container does not remove files stored in the host directory.

Useful listing options:

- `ls -l`: long listing.
- `ls -la`: long listing including hidden entries.
- `-a` means all entries, including names beginning with a dot.

---

## 12. Docker Volumes and Persistent Storage

### Why volumes are needed

A container has its own writable filesystem layer. Data stored only in this layer is removed when the container is removed.

Docker volumes provide persistent storage that exists independently of containers.

### Create and inspect a named volume

```bash
docker volume create my-first-volume
docker volume inspect my-first-volume
```

Important fields:
- `Name`: volume name.
- `Driver`: storage driver, usually `local`.
- `Mountpoint`: internal location where Docker stores volume data.
- `Scope`: whether the volume is local or global.

With Docker Desktop and WSL2, the mountpoint shown by `inspect` is inside Docker Desktop's Linux environment, not necessarily a path to browse directly from the Ubuntu distribution.

### Attach a volume to a container

```bash
docker run -it --name volume-demo -v my-first-volume:/data ubuntu bash
```

The syntax is:

```text
-v VOLUME_NAME:CONTAINER_PATH
```

Inside the container, create and read a file:

```bash
echo "Hello from Docker volume" > /data/hell0.txt
cat /data/hell0.txt
```

The filename used in our experiment was `hell0.txt` (with the digit zero).

Exit and remove the container:

```bash
exit
docker rm volume-demo
```

Create another container with the same volume:

```bash
docker run --rm -it -v my-first-volume:/data ubuntu bash
```

Retrieve the previous data:

```bash
cat /data/hell0.txt
```

The data survives because the named volume has an independent lifecycle from the container.

### Bind mounts vs named volumes

| Bind mount | Named volume |
|---|---|
| Uses an existing host directory or file | Uses Docker-managed storage |
| Host path is explicitly specified | Volume is referenced by name |
| Useful for source code and development | Useful for persistent application data |
| Example: `-v "$(pwd):/app"` | Example: `-v my-first-volume:/data` |

Removing a container does not automatically remove a named volume. Removing the volume itself permanently deletes its stored data.

---

## 13. Docker Port Publishing

Containers can listen on ports internally without automatically making those ports accessible through the host.

### Publish a container port

```bash
docker run -d --name nginx-demo -p 8080:80 nginx
```

Port mapping syntax:

```text
-p HOST_PORT:CONTAINER_PORT
```

In this example:
- Host port: `8080`.
- Container port: `80`.
- Nginx listens on port `80` inside the container.
- The application can be accessed through `http://localhost:8080` on the host.

We verified the service with:

```bash
docker ps
curl http://localhost:8080
```

### `EXPOSE` vs `-p`

- `EXPOSE 80` in a Dockerfile documents the port the application listens on.
- `-p 8080:80` publishes the container port to the host.
- `EXPOSE` alone does not publish a port.

---

## 14. Docker Networking

Docker networks allow containers to communicate with each other.

### Create a custom network

```bash
docker network create ci-network
```

### Connect an existing container

```bash
docker network connect ci-network nginx-demo
```

This adds the network connection to the existing container; it does not require recreating the container.

### Inspect a network

```bash
docker network inspect ci-network
```

Important fields:
- `Driver`: network type.
- `Subnet`: IP address range assigned to the network.
- `Gateway`: network gateway.
- `Containers`: containers connected to the network.
- `IPv4Address`: IP address assigned to each container.

### Bridge networks and container-name DNS

A bridge network is a virtual network on a single Docker host.

On a user-defined bridge network, Docker provides DNS-based service discovery. Containers on the network can communicate using container names instead of relying on hardcoded IP addresses.

We observed:
- `nginx-demo`: `172.20.0.2`.
- `redis-demo`: `172.20.0.3`.

These addresses are examples from this particular network; container IPs can change when containers are recreated.

### Start Redis on the custom network

```bash
docker run -d --name redis-demo --network ci-network redis:8-alpine
```

Redis listens on its default internal port `6379`.

We did not publish this port using `-p`, because our test client communicates with Redis through the Docker network.

---

## 15. Redis CLI: Testing Container Communication

### What is Redis CLI?

Redis CLI stands for Redis Command-Line Interface. It is a client tool used to communicate directly with a Redis server.

Similar tools include:
- `mongosh` for MongoDB.
- `psql` for PostgreSQL.
- `redis-cli` for Redis.

The Redis server stores and processes data. Redis CLI is a client that sends commands to the server and displays responses.

### Connect to Redis from another container

```bash
docker run -it --rm --network ci-network redis:8-alpine redis-cli -h redis-demo
```

Command breakdown:
- `-it`: interactive terminal.
- `--rm`: remove the temporary client container when it exits.
- `--network ci-network`: connect the client to the custom network.
- `redis:8-alpine`: image containing Redis and Redis CLI.
- `redis-cli`: start the Redis command-line client.
- `-h redis-demo`: connect using the Redis server's container name as the hostname.

The Redis prompt looks like:

```text
redis-demo:6379>
```

### Basic Redis commands

Check connectivity:

```redis
PING
```

Expected response:

```text
PONG
```

Store a value:

```redis
SET name "Utkarsh"
```

Retrieve a value:

```redis
GET name
```

Delete a key:

```redis
DEL name
```

Increment a counter:

```redis
INCR visits
```

We used `PING`, `SET name "Utkarsh"`, and `GET name` to test communication and basic data operations.

### Why use a temporary Redis CLI container?

The Redis CLI container is a client/testing tool. It is separate from the Redis server container. We used it to test connectivity without changing the Nginx container.

Because both client and server containers are connected to `ci-network`, the client can resolve `redis-demo` using Docker's network DNS. Redis's port did not need to be published to the host.

---

## 16. Important Docker Commands Learned

| Goal | Command |
|---|---|
| Check Docker CLI version | `docker --version` |
| Inspect Docker Engine | `docker info` |
| List running containers | `docker ps` |
| List all containers | `docker ps -a` |
| List local images | `docker images` |
| Create a named volume | `docker volume create NAME` |
| List volumes | `docker volume ls` |
| Inspect a volume | `docker volume inspect NAME` |
| Remove a volume | `docker volume rm NAME` |
| Create a network | `docker network create NAME` |
| List networks | `docker network ls` |
| Inspect a network | `docker network inspect NAME` |
| Connect a container to a network | `docker network connect NETWORK CONTAINER` |
| Publish a container port | `docker run -p HOST_PORT:CONTAINER_PORT IMAGE` |
| Run a container in the background | `docker run -d IMAGE` |
| Remove a container | `docker rm CONTAINER` |

---

## 17. How These Concepts Apply to CI/CD

A typical application infrastructure might contain:
- Node.js API container.
- Redis container for caching or queues.
- PostgreSQL container for persistent database storage.
- Custom Docker network for internal communication.
- Named volumes for data that must survive container recreation.

In a CI pipeline:
- Containers can provide isolated application environments.
- Bind mounts can make source code available to a container.
- Volumes can preserve data where required.
- Networks allow test applications to communicate with service containers.
- Port publishing makes services accessible from the host when needed.

Not every CI job needs persistent storage. Temporary test environments are often disposable, while databases that need to retain data require an appropriate persistence strategy.

---
