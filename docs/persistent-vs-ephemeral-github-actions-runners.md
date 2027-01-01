# Persistent vs Ephemeral GitHub Actions Runners

## 1. Why runner lifecycle matters

A GitHub Actions job and the machine that executes it are different things.

- A **job** is a unit of work defined in a workflow.
- A **runner** is the agent and execution environment that runs the job.
- A **runner registration** is GitHub's record of a runner.
- The **execution environment** is the machine, VM, or container where commands actually run.

Deleting a workflow run or job does not clean the machine that executed it. Files, installed packages, configuration changes, and other state may remain on that machine.

## 2. Persistent runners

A persistent runner is registered and reused for multiple jobs.

Typical lifecycle:

1. Start the runner agent.
2. The runner connects to GitHub and becomes available.
3. GitHub assigns a matching job.
4. The runner executes the job and reports its result.
5. The runner returns to waiting for another job.

Our current runner, `msi-ubuntu-wsl`, is persistent. We start it manually from `~/actions-runner` with:

```bash
./run.sh
```

### Advantages
- Simple to set up and operate.
- No need to provision a new environment for every job.
- Can reduce startup time.
- Can reuse installed tools and caches.

### Trade-offs
- State can remain between jobs.
- Jobs can affect the environment used by later jobs.
- A compromised job may affect subsequent jobs or the host, depending on permissions and isolation.
- The runner needs ongoing maintenance.

A persistent runner can still use clean workspaces or containers for individual jobs, but persistence means the runner environment itself is reused.

## 3. Ephemeral runners

An ephemeral runner is intended to accept one job and then deregister.

A typical lifecycle is:

1. Provision a fresh execution environment.
2. Start and register the runner.
3. The runner accepts one job.
4. The job completes.
5. The runner deregisters.
6. The underlying environment is destroyed or cleaned up.

GitHub Actions supports ephemeral runner configuration with the `--ephemeral` option when configuring a runner. An ephemeral runner automatically deregisters after it completes one job.

The infrastructure that created the runner is still responsible for cleaning up the underlying VM, container, or pod.

### Advantages
- Reduces state carried from one job to another.
- Makes it easier to provide a fresh environment per job.
- Fits dynamic provisioning and autoscaling.
- Limits the lifetime of a runner registration.

### Trade-offs
- Provisioning and startup add overhead.
- Dependencies may need to be installed or retrieved repeatedly.
- Caching requires deliberate design.
- An orchestrator or other automation is needed to create and clean up environments reliably.

Ephemeral does not automatically mean secure. Host access, credentials, network permissions, mounted volumes, and the isolation boundary still matter.

## 4. Deleting a job is not the same as cleaning the runner

Consider a job that installs packages, creates files, or changes system configuration.

Deleting the job record in GitHub does not undo those changes on the machine.

Keep these operations separate:

| Operation | What it affects |
|---|---|
| Delete a workflow run or job | GitHub's workflow history |
| Deregister a runner | GitHub's runner registration |
| Destroy a container or VM | The execution environment |
| Clean a workspace | Files in the selected workspace |

These operations solve different problems.

## 5. Why use Docker?

Docker is not required to make a runner ephemeral. A runner can run directly on a freshly provisioned VM or physical machine and be removed after its job.

Docker is one way to package and dispose of a runner environment.

For example:

1. Start a container containing the runner software and required tools.
2. Register and run the agent inside the container.
3. Execute a job.
4. Deregister the runner, where appropriate.
5. Remove the container.

Removing a container discards its writable container-layer changes. However, mounted volumes and changes made to external services or the host can persist.

Containers also share the host operating-system kernel. They provide useful isolation, but they are not equivalent to separate virtual machines.

### Docker is a mechanism; ephemeral is a lifecycle

- **Ephemeral** describes how long a runner is intended to exist.
- **Docker** is one possible way to package and run that environment.
- **Kubernetes** can orchestrate runner pods and their lifecycle.

We will use Docker to learn reproducible environments, container lifecycle management, resource limits, and the foundations needed for Kubernetes orchestration—not because Docker is mandatory for ephemeral runners.

## 6. Runner registration versus container lifecycle

Removing a container does not, by itself, remove the runner registration from GitHub.

If a persistent runner is stopped or its container disappears without deregistration, GitHub may continue to show the registration as offline.

With an ephemeral runner configured using `--ephemeral`, the runner automatically deregisters after completing one job. The infrastructure controller must still remove the underlying container, VM, or pod.

A production lifecycle therefore coordinates:

1. Runner registration and authentication.
2. Job execution.
3. Runner deregistration.
4. Infrastructure cleanup.

## 7. Persistent versus ephemeral

| Dimension | Persistent runner | Ephemeral runner |
|---|---|---|
| Intended use | Multiple jobs | One job |
| Environment reuse | Yes | Fresh environment per runner |
| Startup overhead | Usually lower after initial startup | Provisioning per job |
| State between jobs | May remain | Reduced when environment is destroyed |
| Scaling | Often fixed or manually managed | Suits dynamic provisioning |
| Operations | Simpler | Requires lifecycle automation |

## 8. How this connects to Kubernetes and ARC

At larger scale, teams may not want to keep a fixed fleet of runners running all day.

A controller can create runner instances when jobs need them and clean them up after execution. Actions Runner Controller (ARC) provides Kubernetes-based management of GitHub Actions runner scale sets.

The conceptual flow is:

```text
GitHub Actions job
        |
        v
Runner scale set / controller
        |
        v
Create runner pod
        |
        v
Runner executes one job
        |
        v
Runner deregisters
        |
        v
Pod is cleaned up
```

The exact provisioning and cleanup behavior depends on the runner scale set configuration and the infrastructure setup.

## 9. Key takeaways

1. Deleting a GitHub job does not clean the machine that ran it.
2. Persistent runners are reused across jobs.
3. Ephemeral runners are intended to execute one job and then deregister.
4. Removing a container and deregistering a runner are separate operations.
5. Docker is optional; it is one way to package a disposable runner environment.
6. Ephemeral environments improve isolation opportunities, but do not guarantee security by themselves.
7. Kubernetes and ARC help orchestrate runner provisioning, scaling, and cleanup.

**Mental model:** A job is the work, a runner is the worker, registration is GitHub's record of that worker, and the execution environment is where the work happens.
