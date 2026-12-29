# Docker Fundamentals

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
