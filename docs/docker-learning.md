# Docker Learning Notes

Practical notes from setting up Docker Desktop with Ubuntu on WSL2. These notes record commands we have run and the concepts demonstrated so far.

## 1. Our environment

```
Windows 11
└── WSL2
    └── Ubuntu (development terminal)
        └── Docker CLI
            └── Docker Desktop's Docker Engine
                └── Linux containers

```

- **WSL2** provides a Linux environment on Windows using a lightweight virtualized Linux kernel.
- **Docker Desktop** manages the Docker Engine for this setup.
- The **Docker CLI** is the command-line client used to send commands to the Engine.
- A typical Linux container has its own isolated userspace and filesystem, but shares the underlying Linux kernel; it is not a full virtual machine.

Check the CLI version:

```
docker --version
```

Show Docker client and server information:

```
docker info
```

In `docker info`, the **Client** section describes the CLI and the **Server** section describes the Docker Engine. Seeing both sections with server details confirms that the CLI can communicate with the Engine.

## 2. Images and containers

- **Image:** a reusable, packaged template containing the filesystem and configuration needed to start a container.
- **Container:** an instance created from an image. It has its own lifecycle and writable container layer.
- One image can be used to create many containers.
- Containers created from the same image are separate instances, although they still share the host's underlying resources and kernel.

A container normally stops when its main process finishes. An exit status of `0` conventionally means the process completed successfully.

## 3. Listing containers

| **Command**                                   | **Description**                                                                               |
| --------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `docker ps`                                   | Lists running containers only.                                                                |
| `docker ps -a`                                | Lists all containers, including stopped/exited containers. `-a` is the short form of `--all`. |
| `docker ps -a --filter status=exited`         | Lists containers whose status is exited.                                                      |
| `docker ps -a --filter status=running`        | Lists running containers.                                                                     |
| `docker ps -a --filter ancestor=redis`        | Lists containers created from an image matching the Redis image reference.                    |
| `docker ps -a --filter ancestor=redis:latest` | Filters by the Redis image with the `latest` tag.                                             |
| `docker ps -a --filter ancestor=hello-world`  | Finds containers created from the `hello-world` image.                                        |

### Understanding `--filter`

A filter is a condition used to narrow the command's results. Its syntax is:

```
--filter key=value

```

Examples:

- `ancestor=redis:latest` — filter by the image used to create a container.
- `status=exited` — filter by container status.
- `name=devfeed` — filter by a container name containing the specified text.

These are incomplete/invalid because they do not provide the required `key=value` condition:

```
docker ps -a --filter hello-world
docker ps -a --filter only:hello-world
docker ps -a --filter ancestor
```

Docker reports that the filter must use the `key=value` format.

**Flag reminder:** `-a` means “all” for `docker ps`, but a flag's meaning depends on the command it belongs to.

## 4. Listing images

```
docker images
```

Lists images available locally.

Useful details in the output:

- **REPOSITORY / IMAGE:** the image name.
- **TAG:** a label identifying a version or variant.
- **IMAGE ID:** identifier for the image.
- **In Use (U):** Docker indicates that the image is referenced by at least one container.

An image reference commonly has this format:

```
image-name:tag

```

Examples:

| **Reference**      | **Meaning**                                        |
| ------------------ | -------------------------------------------------- |
| `redis`            | Redis image with the default `latest` tag implied. |
| `redis:latest`     | Redis image explicitly using the `latest` tag.     |
| `redis:8`          | Redis image using the `8` tag.                     |
| `redis:8-alpine`   | Redis image using the `8-alpine` tag.              |
| `redis@sha256:...` | Image addressed by a content digest.               |

Omitting the tag is equivalent to specifying `:latest` for the default image reference. The `latest` tag is not a guarantee that the image is the newest version, and tags can move over time.

Specifying a version tag gives more control over which version is requested. For stronger reproducibility, a digest pins the exact image content. Version pinning does not remove the need to apply security updates deliberately.

## 5. Running a simple container

```
docker run hello-world
```

What happens:

1. The Docker CLI sends the request to the Docker Engine.
2. The Engine checks whether the image is available locally.
3. If needed, the Engine pulls the image from its registry (Docker Hub in this example).
4. The Engine creates and starts a container from the image.
5. The container runs its configured program, which prints a message.
6. The program finishes, so the container exits.

The `hello-world` program is short-lived. Its container exits with status `0` after printing the message.

Running `docker run hello-world` again normally reuses the locally available image and creates a **new container**. It does not restart the previous exited container.

Inspect the resulting container:

```
docker ps -a --filter ancestor=hello-world
```

## 6. Running an interactive Ubuntu container

```
docker run -it ubuntu bash
```

| **Part** | **Description**                                                 |
| -------- | --------------------------------------------------------------- |
| `docker` | Runs the Docker CLI.                                            |
| `run`    | Creates and starts a new container.                             |
| `-i`     | Keeps standard input open so you can interact with the process. |
| `-t`     | Allocates a terminal (TTY).                                     |
| `-it`    | Combines interactive input and a terminal.                      |
| `ubuntu` | Image used to create the container.                             |
| `bash`   | Command started inside the container: the Bash shell.           |

Inside the container, the prompt looked similar to:

```
root@<container-id>:/#

```

This is different from the WSL prompt:

```
ukyp2014@MSI:~$

```

The container prompt showed that the shell was running as the container's default `root` user. Root inside a container is not automatically the Windows administrator or the root user of the WSL distribution.

## 7. Basic Linux commands used inside the container

| **Command**           | **Description**                                                                                                                     |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `whoami`              | Prints the current username.                                                                                                        |
| `pwd`                 | Prints the current working directory.                                                                                               |
| `ls`                  | Lists entries in the current directory.                                                                                             |
| `ls /`                | Lists entries in the filesystem root directory, regardless of the current directory.                                                |
| `ls -l`               | Lists entries in long format, including permissions, ownership and other details.                                                   |
| `ls -la`              | Long format and includes hidden entries (names beginning with a dot).                                                               |
| `ls -lh`              | Long format with human-readable file sizes.                                                                                         |
| `cat file.txt`        | Prints a file's contents to the terminal.                                                                                           |
| `cat /etc/os-release` | Displays Linux distribution identification details.                                                                                 |
| `touch file.txt`      | Creates an empty file if it does not exist, or updates its timestamps if it does.                                                   |
| `exit`                | Exits the current shell. In an interactive container started with Bash as its main process, this ends Bash and the container stops. |

### `ls` versus `ls /`

- `ls` lists the current working directory.
- `ls /` lists the top-level root directory.
- `pwd` tells you which directory is current.

Linux has one directory tree rooted at `/`. This differs from Windows drive-letter paths such as `C:\`.

### `cat`

The name comes from “concatenate”. It can print one or more files to standard output:

```
cat file.txt
cat file1.txt file2.txt
cat -n file.txt
```

It is useful for reading configuration and text files. It is not an interactive text editor; use an editor such as `nano` when you need to edit a file.

## 8. Container filesystem isolation experiment

Inside the interactive Ubuntu container, we ran:

```
touch docker-test.txt
ls
exit
```

The file appeared in the container's current directory (`/`). After exiting to WSL, we ran:

```
ls
ls /
ls ~/projects/personal-ci-platform
```

The file did not appear in the WSL home directory or project directory. This demonstrated that the container has its own filesystem view and that files created in its writable layer do not automatically appear in the WSL filesystem.

**Important:** Exiting a container does not by itself remove it. The stopped container and its writable layer can remain until the container is removed. The file was not necessarily deleted when we exited.

This is filesystem isolation, not absolute isolation: containers can deliberately share files through bind mounts or volumes, which we will study next.

## 9. CI/CD connection

A CI job commonly performs work and then finishes:

1. A runner accepts or coordinates a job.
2. The job environment is prepared.
3. Source code is checked out.
4. Dependencies are installed.
5. Tests, linting or builds run.
6. Results are reported.
7. The job environment may be stopped and removed.

A job container can provide a project-specific environment, for example Node.js 20 for one job and Node.js 22 for another. Separate containers help isolate their filesystems and dependencies. They still share underlying host resources such as CPU and memory.

The runner and job container are not the same thing. A persistent runner can accept another job after one finishes; an ephemeral runner environment is discarded after its job.

## 10. Commands to remember

| **Goal**                          | **Command**                                |
| --------------------------------- | ------------------------------------------ |
| Check Docker CLI version          | `docker --version`                         |
| Inspect Docker Engine             | `docker info`                              |
| List running containers           | `docker ps`                                |
| List all containers               | `docker ps -a`                             |
| Filter containers by image        | `docker ps -a --filter ancestor=IMAGE:TAG` |
| List local images                 | `docker images`                            |
| Run a test container              | `docker run hello-world`                   |
| Start an interactive Ubuntu shell | `docker run -it ubuntu bash`               |
| Exit the interactive shell        | `exit`                                     |

## Progress

- [x] Installed Docker Desktop and enabled Ubuntu WSL integration.
- [x] Verified Docker CLI and Engine connectivity.
- [x] Inspected running and stopped containers.
- [x] Inspected local images and image tags.
- [x] Ran the `hello-world` container.
- [x] Ran an interactive Ubuntu container.
- [x] Practiced basic Linux filesystem commands.
- [x] Observed container filesystem isolation.
- [ ] Learn bind mounts and Docker volumes.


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

## Progress

- [x] Installed Docker Desktop and enabled Ubuntu WSL integration.
- [x] Verified Docker CLI and Engine connectivity.
- [x] Inspected running and stopped containers.
- [x] Inspected local images and image tags.
- [x] Ran the `hello-world` container.
- [x] Ran an interactive Ubuntu container.
- [x] Practiced basic Linux filesystem commands.
- [x] Observed container filesystem isolation.
- [x] Learned and tested bind mounts.
- [x] Created and tested a named Docker volume.
- [x] Verified volume data survives container removal.
- [x] Learned Docker port publishing.
- [x] Created and inspected a user-defined bridge network.
- [x] Tested container-to-container communication using Redis CLI.

---

## 18. Dockerfiles and Building Custom Images

A Dockerfile is a text file containing instructions Docker follows to build an image. It is a repeatable way to prepare an environment instead of manually installing software every time a container starts.

### Why choose a base image?

A Docker image needs a starting filesystem and userspace. `FROM` selects that starting image. Ubuntu is a general-purpose Linux distribution with familiar tools and a large package ecosystem, but it is not mandatory.

Other common starting points include:

| Base image | Typical reason to use it |
|---|---|
| `ubuntu:24.04` | General-purpose Ubuntu environment and Ubuntu package ecosystem. |
| `debian:bookworm` | Debian-based environment. |
| `alpine:3.22` | Small image; uses the `apk` package manager rather than APT. |
| `node:22-bookworm` | Node.js 22 is already installed on a Debian-based image. |
| `node:22-alpine` | Node.js 22 on a smaller Alpine-based image. |
| `python:3.13-slim` | Python runtime on a slim Debian-based image. |

Choose a base image based on the software and system libraries the application needs, compatibility, security updates, and image size. A smaller image is not automatically the best choice if it lacks required tools or libraries.

### Our first Dockerfile

We created `docker/dockerfile-demo/Dockerfile` with:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y curl

CMD ["bash"]
```

Instruction meanings:

- `FROM ubuntu:24.04`: use the Ubuntu 24.04 image as the base for this image.
- `RUN`: execute a command during image building. Its result becomes part of the image's filesystem/layers.
- `&&`: run the command on the right only if the command on the left succeeds.
- `CMD ["bash"]`: set the default command to run when a container starts from this image, unless a different command is supplied.

Important distinction: `RUN` executes while the image is being built; `CMD` specifies the default process when a container is started.

### What are APT and apt-get?

APT is the package-management system used by Debian-based distributions such as Ubuntu. `apt` and `apt-get` are command-line interfaces to that package-management system.

- `apt` is designed to be convenient for interactive terminal use and commonly displays user-friendly progress information.
- `apt-get` has a more traditional, stable command-line interface and is commonly used in scripts and Dockerfiles.
- Both can perform operations such as updating package indexes and installing packages.

Examples of equivalent operations:

```bash
sudo apt update
sudo apt-get update

sudo apt install curl
sudo apt-get install curl
```

The `update` operation refreshes the local package indexes from configured repositories. It does not itself install packages or upgrade already-installed software. `upgrade` is a separate operation that upgrades installed packages when updates are available.

### Why update before installing?

The package manager uses local package indexes to know which packages and versions are available in configured repositories. Refreshing those indexes before installation helps the install command use current repository metadata.

In a Dockerfile, the common pattern is:

```dockerfile
RUN apt-get update && apt-get install -y curl
```

Keeping the update and install in the same `RUN` instruction also avoids reusing a cached package-index update from an earlier build while creating a later image layer that tries to install packages from stale indexes.

### What does sudo do?

`sudo` runs the following command with elevated privileges. It is not itself a package manager or an update operation. For example, `sudo apt update` means run the `apt` program's `update` operation with elevated privileges.

Dockerfile build commands generally run as root unless the Dockerfile changes the user, so `sudo` is normally unnecessary inside this Dockerfile.

### What does -y mean?

In this command:

```bash
sudo apt-get install -y curl
```

- `install` is the APT operation.
- `-y` tells APT to automatically answer yes to confirmation prompts.
- `curl` is the package name being installed.

The `-y` option belongs to `apt-get install`, not to curl. It is useful in automated builds because the build should not pause for someone to answer an interactive confirmation prompt.

### What is curl?

`curl` is a command-line tool for transferring data to or from URLs. It can make HTTP and HTTPS requests, interact with APIs, download content, and inspect server responses. It is a client tool, not a web server.

Examples:

```bash
curl https://example.com
curl -I https://github.com
curl -L https://example.com
curl -o page.html https://example.com
```

- `curl https://example.com` requests the resource and prints the response body.
- `-I` requests headers only (a HEAD request).
- `-L` follows HTTP redirects.
- `-o page.html` writes the response body to a file named `page.html`.

In application and CI work, curl can be used to call an API, check an HTTP endpoint, download a file, or perform a basic service-health check. We installed it in this example to practise adding software to a custom image; it is not required by every Docker image.

### Build the custom image

From the `docker/dockerfile-demo` directory, we ran:

```bash
docker build -t my-ubuntu:v1 .
```

Command breakdown:

- `docker build`: build an image from a Dockerfile and build context.
- `-t`: short form of `--tag`; assigns the image name and tag.
- `my-ubuntu:v1`: image name `my-ubuntu` and tag `v1`.
- `.`: use the current directory as the build context. Docker looks for a file named `Dockerfile` there by default.

The build output showed Docker loading the Dockerfile, retrieving the Ubuntu base-image metadata, loading the build context, executing the `RUN` instruction, and exporting/tagging the resulting image as `my-ubuntu:v1`.

The `-t` option is specific to tagging the built image. It is different from `--name`, which names a container when using `docker run`. Docker options have meanings defined by the particular command; do not assume a short option has the same meaning in every command.

### Run and verify the custom image

We started a container with:

```bash
docker run -it --rm my-ubuntu:v1
```

- `-i`: keep standard input open.
- `-t`: allocate a terminal (TTY).
- `--rm`: remove the container automatically when it exits.
- `my-ubuntu:v1`: the image to create the container from.

The Dockerfile's `CMD ["bash"]` starts the Bash shell. Inside the container, we ran:

```bash
curl --version
```

The output showed curl `8.5.0`, confirming curl was installed in the image during the build. We also planned to test actual HTTP requests with:

```bash
curl -I https://example.com
curl https://example.com
```

The first requests response headers; the second requests the response body.

### Image vs container: what this experiment proved

The Dockerfile described how to prepare the environment. `docker build` turned those instructions into the reusable image `my-ubuntu:v1`. `docker run` created a container from that image. Because curl was installed at build time, a new container created from the image already had curl available; we did not need to install it manually after starting the container.

---

## Progress (Dockerfiles)

- [x] Created a Dockerfile using Ubuntu as the base image.
- [x] Learned the purpose of `FROM`, `RUN`, and `CMD`.
- [x] Compared `apt` and `apt-get` and understood package-index updates.
- [x] Learned what curl does and why it can be useful in CI.
- [x] Built the `my-ubuntu:v1` image.
- [x] Started a container from the custom image and verified curl was installed.
- [x] Observed Docker build-cache behavior across repeated builds.
- [x] Compared the condensed build progress display with plain build logs.

## 19. Docker build layers and cache

We added another instruction to the Dockerfile:

```dockerfile
RUN echo "Learning Docker layers and caching"
```

`echo` prints the supplied text to standard output. Because this is a `RUN` instruction, Docker executes it while building the image, not when a container starts.

### What we observed

On the first rebuild after adding the instruction, the output included:

```text
[2/3] RUN apt-get update && apt-get install -y curl   CACHED
[3/3] RUN echo "Learning Docker layers and caching"
```

The package-install step was reused from cache, while the new `echo` step executed. On the next identical build, both steps were marked `CACHED`.

This demonstrates that Docker can reuse the result of a previous build step when the instruction and its relevant inputs have not changed. Reusing cached results makes repeated builds faster. If an earlier instruction or relevant input changes, that step and later dependent steps may need to run again.

### Why didn't the text appear in the build output?

The default BuildKit progress display is a condensed, interactive summary. It showed that the `RUN echo ...` instruction executed, but it did not visibly show the command's printed text in the summary.

To display detailed plain-text build logs, we ran:

```bash
docker build --no-cache --progress=plain -t my-ubuntu:v3 .
```

Command breakdown:

- `--no-cache`: do not reuse cached build results for this build.
- `--progress=plain`: use plain-text progress output, making command output easier to inspect.
- `-t my-ubuntu:v3`: tag the image as `my-ubuntu:v3`.
- `.`: use the current directory as the build context.

With plain progress output, the text `Learning Docker layers and caching` appeared in the build logs. The `--no-cache` option makes the build steps run again; it is useful for this demonstration, but is not something to add to every normal build because it removes the speed benefit of the cache.

### Build-time output vs container-startup output

- `RUN echo "..."` prints while Docker is building the image.
- `CMD [...]` defines the default command that runs when a container starts.

For example, a `CMD` that runs `echo` would print when the container starts, which is a different lifecycle stage from a Dockerfile `RUN` instruction.

### A note about Dockerfile instructions and layers

`FROM` selects the base image. `RUN` executes commands during the build and normally creates a filesystem layer containing the changes made by those commands. `CMD` sets image startup configuration; it does not install software or create a filesystem change. BuildKit can cache build steps, but not every Dockerfile instruction corresponds to a new filesystem layer.

