# CI/CD Infrastructure: The Essential 20%

## Purpose

This guide captures the core concepts that provide the strongest foundation for understanding CI/CD infrastructure and the Personal CI/CD Runner Infrastructure project.

The goal is not to memorise every GitHub Actions feature. It is to understand the execution model, runner lifecycle, job routing, isolation, containerisation, capacity, and orchestration.

## 1. The CI/CD execution model

Understand these five terms:

| Concept | Meaning |
|---|---|
| Event | Something that triggers automation, such as a push, pull request, or manual trigger |
| Workflow | The automation definition, usually a YAML file in `.github/workflows/` |
| Job | A unit of work defined inside a workflow |
| Runner | The machine or execution environment that runs a job |
| Step | An individual action or command within a job |

The basic flow is:

```text
Event
  |
  v
Workflow
  |
  v
Job
  |
  |  runner selected by runs-on
  v
Runner
  |
  v
Steps execute
  |
  v
Result reported to GitHub
```

## 2. Runners and their lifecycle

A runner is an execution agent. It connects to GitHub, waits for work, executes assigned jobs, and reports their results.

Important lifecycle concepts:

- **Registration:** associates the runner with a repository or organisation.
- **Connection:** the runner establishes communication with GitHub.
- **Listening:** the runner waits for an eligible job.
- **Execution:** the runner performs the job's steps.
- **Completion:** the runner reports the result and becomes available for more work.
- **Offline:** the runner is not connected or its process is not running.

| State | Meaning |
|---|---|
| Idle | Connected and available for a job |
| Busy | Executing a job |
| Offline | Not currently connected to GitHub |

The project's current runner, `msi-ubuntu-wsl`, is a persistent self-hosted runner running inside Ubuntu on WSL2.

## 3. Runner selection and labels

GitHub needs to know which runner should execute each job. The `runs-on` property specifies the labels a runner must match.

The current runner has these default labels:

```text
self-hosted
Linux
X64
```

A simple workflow can use:

```yaml
runs-on: self-hosted
```

Or request all three labels:

```yaml
runs-on: [self-hosted, Linux, X64]
```

When multiple labels are specified, the runner must match all of them.

Later, custom labels can represent workload profiles, for example:

```text
ci-small
ci-test
ci-build
```

This lets workflows route different kinds of work to suitable runner pools. Labels identify and select runners; they do not themselves allocate CPU or memory.

## 4. Persistent vs. ephemeral runners

This is a major infrastructure design decision.

### Persistent runner

- Installed or created and kept available.
- Can execute multiple jobs over its lifetime.
- Its machine or environment may retain files, caches, and configuration between jobs.
- Requires care to avoid state leaking between jobs.

### Ephemeral runner

- Intended to execute a job and then be discarded.
- Helps reduce cross-job contamination by providing a fresh runner environment.
- Requires infrastructure that can create and remove runner instances.
- Is commonly used in more automated and scalable runner platforms.

A persistent runner is useful for learning and controlled workloads. Ephemeral runners are valuable when isolation and clean environments are important.

## 5. Docker's role in CI/CD

A runner and a Docker container are not the same thing.

- **Runner:** the agent that receives and executes a workflow job.
- **Docker:** a container platform that can package and run applications and supporting services.
- **Container:** an instance created from an image.

A runner can execute directly on a machine and use Docker to:

- Build application images.
- Run databases and other services needed for tests.
- Package applications for deployment.
- Run containerised tools or workloads.

The current project environment is:

```text
GitHub Actions
      |
      v
Ubuntu on WSL2
      |
      v
Self-hosted runner process
      |
      v
Docker Desktop integration
```

The successful runner-check workflow verified that the runner could execute `docker --version` and `docker compose version`.

## 6. Resources and concurrency

CI infrastructure must have enough capacity for the jobs it receives.

Key questions include:

- How many jobs can run at the same time?
- How many runners are available?
- How much CPU and memory does each job need?
- What happens when every runner is busy?
- How should capacity change when demand increases?

Example workload profiles:

| Profile | Example CPU request | Example memory request | Typical workload |
|---|---:|---:|---|
| `ci-small` | 2 CPU | 4 GiB | Linting and lightweight checks |
| `ci-test` | 4 CPU | 12 GiB | Test workloads |
| `ci-build` | 12 CPU | 28 GiB | Resource-intensive builds |

These are illustrative profiles, not requirements for this laptop or recommendations for local execution.

The current MSI laptop has 8 GB of RAM, so local resource-intensive workloads must be planned carefully.

## 7. Orchestration and autoscaling

A manually installed runner is a useful starting point, but larger environments need automated management.

Important technologies:

- **Kubernetes:** orchestrates containerised workloads across a cluster.
- **K3s:** a lightweight Kubernetes distribution suitable for learning and smaller environments.
- **Helm:** packages and configures applications deployed to Kubernetes.
- **Actions Runner Controller (ARC):** manages GitHub Actions runner scale sets on Kubernetes.
- **Autoscaling:** adjusts available runner capacity in response to demand.

A larger platform can create runners when jobs are queued and remove them when they are no longer needed. This is the direction of the project's later Kubernetes and ARC stages.

## 8. Recommended learning order

1. **CI/CD execution model:** event → workflow → job → runner → steps.
2. **Runner lifecycle:** registration, connection, listening, execution, completion, and offline states.
3. **Labels and scheduling:** how GitHub chooses a runner for a job.
4. **Persistent vs. ephemeral runners:** lifecycle, isolation, and state.
5. **Docker in CI:** images, containers, services, and containerised execution.
6. **Resources and concurrency:** capacity, queues, and workload sizing.
7. **Kubernetes and ARC:** orchestration and runner autoscaling.

Build a practical understanding of each before moving to the next.

## 9. Topics to postpone

These are useful, but they are not the first concepts to master:

- Custom GitHub Actions.
- Advanced YAML expressions.
- Complex reusable workflows.
- GitHub API automation.
- Custom runner plugins.
- Advanced Helm templating.
- Multi-cluster Kubernetes.
- Advanced Prometheus alert tuning.

Return to these when a project requirement makes them relevant.

## 10. The key mental model

**The runner is infrastructure. The workflow is the workload.**

GitHub Actions defines and coordinates the work. The runner provides the environment that executes it. Docker can provide containerised workloads and supporting services. Kubernetes and ARC can later manage runner instances and scale capacity.

A useful next learning exercise is to trace exactly what happens between GitHub receiving a workflow trigger and the Ubuntu runner executing the first command.
