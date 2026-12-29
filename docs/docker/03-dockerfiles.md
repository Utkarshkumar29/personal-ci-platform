# Dockerfiles and Custom Images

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

---
