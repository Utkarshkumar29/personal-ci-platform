# GitHub Actions: Self-Hosted Runner Setup

## Goal

Register and run a repository-level self-hosted GitHub Actions runner on Ubuntu running under WSL2.

Repository: `Utkarshkumar29/personal-ci-platform`

Runner name: `msi-ubuntu-wsl`

## 1. What is a self-hosted runner?

A GitHub Actions runner is an agent that receives workflow jobs from GitHub and executes their steps.

With a GitHub-hosted runner, GitHub provides and manages the machine. With a self-hosted runner, we provide the machine and manage its environment. In this project, the runner process runs inside Ubuntu on WSL2.

High-level flow:

1. A workflow is triggered in GitHub.
2. GitHub looks for an available runner whose labels match `runs-on`.
3. The runner receives the job.
4. It executes the workflow steps locally.
5. It reports the job result to GitHub.

The runner must be running and connected to GitHub to accept jobs.

## 2. Installation location

The runner was installed outside the project repository:

```text
/home/ukyp2014/actions-runner
```

Keeping it outside the repository prevents runner binaries, runtime files, logs, and job workspaces from becoming part of the project source code.

## 3. Download and verify

The runner package (version `2.338.2`) was downloaded from GitHub:

```bash
curl -o actions-runner-linux-x64-2.338.2.tar.gz -L https://github.com/actions/runner/releases/download/v2.338.2/actions-runner-linux-x64-2.338.2.tar.gz
```

- `curl` transfers data from a URL.
- `-o` writes the response to the named file.
- `-L` follows redirects.

The downloaded archive was verified using the SHA-256 checksum displayed by GitHub:

```bash
echo "EXPECTED_SHA256  actions-runner-linux-x64-2.338.2.tar.gz" | shasum -a 256 -c
```

The actual checksum was supplied by GitHub during setup. Verification returned:

```text
actions-runner-linux-x64-2.338.2.tar.gz: OK
```

This confirms that the downloaded archive matches the expected checksum.

## 4. Extract the archive

```bash
tar xzf ./actions-runner-linux-x64-2.338.2.tar.gz
```

- `x`: extract files.
- `z`: decompress gzip data.
- `f`: use the archive file specified next.

Important files and directories:

| Path | Purpose |
|---|---|
| `config.sh` | Configures and registers the runner with GitHub |
| `run.sh` | Starts the runner process |
| `bin/` | Runner binaries and helper scripts |
| `externals/` | Supporting runtime dependencies |
| `env.sh` | Sets up the runner environment |
| `_work/` | Default workspace for workflow jobs |

## 5. Install system dependencies

The runner reported that an ICU dependency required by its .NET runtime was missing.

The runner package provides a dependency installation script:

```bash
sudo ./bin/installdependencies.sh
```

`sudo` runs the script with administrator privileges. It requires the Ubuntu user's password, which may be different from the Windows sign-in password.

If the Ubuntu password is forgotten, open Ubuntu as root from Windows PowerShell:

```powershell
wsl -d Ubuntu -u root
```

Then, inside the root Ubuntu shell:

```bash
passwd ukyp2014
exit
```

Use the new Ubuntu password when `sudo` asks for authentication.

## 6. Register the runner

The runner was registered from:

**Repository → Settings → Actions → Runners → New self-hosted runner → Linux → x64**

The configuration command uses the repository URL and a temporary registration token:

```bash
./config.sh --url https://github.com/Utkarshkumar29/personal-ci-platform --token YOUR_REGISTRATION_TOKEN
```

The registration token is temporary and must be treated as a secret. Never commit it, publish it, or paste it into chat.

Configuration choices:

| Prompt | Value | Reason |
|---|---|---|
| Runner group | `Default` | Suitable for this repository-level learning runner |
| Runner name | `msi-ubuntu-wsl` | Identifies the MSI machine's Ubuntu WSL runner |
| Additional labels | None | Start with the standard labels |
| Work folder | `_work` | Keep the standard workspace directory |

The runner was successfully added to GitHub.

## 7. Runner labels

The runner received these default labels:

- `self-hosted`
- `Linux`
- `X64`

Labels describe runner characteristics and let a workflow select a compatible runner.

For example:

```yaml
runs-on: self-hosted
```

GitHub matches the requested label against available runners. Custom labels for workload profiles can be introduced later; the initial runner uses only the defaults.

## 8. Start the runner

From the runner installation directory:

```bash
./run.sh
```

This starts the runner in the foreground. It connects to GitHub and waits for jobs. Keep this terminal open while the runner is expected to accept work.

The terminal should report a message similar to:

```text
Listening for Jobs
```

In GitHub, check:

**Repository → Settings → Actions → Runners**

The runner should appear as **Idle** when connected and waiting for work.

Press `Ctrl+C` in the terminal to stop the foreground runner process. It will be unavailable until started again.

## 9. Current environment and limitations

- The runner executes inside Ubuntu on WSL2.
- The Windows laptop and Ubuntu environment must be running for this runner to accept jobs.
- This is a learning setup, not an always-on production runner.
- The runner package and workspace are outside the Git repository.
- Docker Desktop is integrated with Ubuntu WSL2, but Docker access from an actual workflow still needs to be tested.
- The initial runner is repository-level and uses the default runner group and labels.

## 10. Security considerations

A self-hosted runner executes workflow code on a machine we manage. A workflow can run commands and access resources available to the runner's user.

Because this repository is public:

- Run only workflows and code that we trust.
- Do not allow untrusted fork pull-request code to execute on this personal runner.
- Do not expose personal files, credentials, or secrets to untrusted jobs.
- Never commit registration tokens or other credentials.
- Be especially careful with privileged workflows and `pull_request_target`; do not check out and execute untrusted pull-request code in a privileged context.

Repository-level registration does not make untrusted workflow code safe. Workflow triggers, permissions, and the code being executed still matter.

## 11. Next milestone

Create a small workflow that targets `runs-on: self-hosted` and reports basic information about the execution environment:

- Current user (`whoami`)
- Linux kernel (`uname -a`)
- Operating-system details (`cat /etc/os-release`)
- Docker CLI availability (`docker --version`)

Then verify that the job runs on `msi-ubuntu-wsl` and inspect the job logs.

Only after this basic workflow works should the project move on to containerising runner environments and exploring ephemeral runners, Kubernetes, K3s, Helm, and Actions Runner Controller (ARC).
