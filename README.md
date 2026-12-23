# SLM Docker capability (slm-dc-docker)

Deployment capability of [Eclipse SLM](https://github.com/eclipse-slm/slm): installs / uninstalls Docker on a resource
and deploys / undeploys services described by a Docker Compose file on it.

## Description

* **Install / uninstall** use the role [`docker`](https://github.com/eclipse-slm/slm-ansible-role-docker) (version
  1.0.12, see `roles/requirements.yml`). It installs Docker from the official Docker repositories on Ubuntu, Debian,
  Raspbian and CentOS, and Docker Desktop (with WSL / Hyper-V / Containers features, Windows containers) on Windows 10;
  other distributions are rejected. Uninstall removes Docker again.
* **Deploy / update** run the role `use` of this repository: the Compose file is started as Compose project
  `<service_id>` (`community.docker.docker_compose_v2` on Linux, `docker compose up -d` in `%TEMP%\<service_id>` on
  Windows). Before, the playbook logs in to the Docker registries given as secret references and logs out afterwards
  (Linux only).
* **Docker Compose >= 2.18.0** (plugin `docker compose`) is required on Linux targets, because
  `community.docker.docker_compose_v2` needs it (variable `docker_compose_min_version` of the role `use`). `install.yml`
  does not touch an existing Docker, so after the installation and before every deploy the version is checked and the
  playbook aborts with a clear message if the plugin is missing or older (update the `docker-compose-plugin` package).
* **Undeploy** removes all containers of the Compose project `<service_id>` together with their volumes and networks.

| Action | Playbook | Connection | Parameters |
|---|---|---|---|
| `INSTALL` (skippable) | `install.yml` | `ssh`, `WinSsh` | none |
| `UNINSTALL` | `uninstall.yml` | `ssh`, `WinSsh` | none |
| `DEPLOY` | `deploy.yml` | `ssh`, `WinSsh` | `service_id`, `docker_compose_file`, optional `slm_secrets.refs.docker_registry_<i>` |
| `UPDATE` | `deploy.yml` | `ssh`, `WinSsh` | same as `DEPLOY` |
| `UNDEPLOY` | `undeploy.yml` | `ssh`, `WinSsh` | `service_id` |

Parameters:

* `service_id` (required for deploy, update, undeploy): id of the service instance, used as the Compose project name.
* `docker_compose_file` (required for deploy, update): the Docker Compose file as a mapping (passed as `definition`
  to `community.docker.docker_compose_v2`).
* `slm_secrets.refs.docker_registry_<i>` (optional): `{address, username, password}` of each Docker registry to log in to.

Supported deployment types: `DOCKER_CONTAINER`, `DOCKER_COMPOSE`. The playbooks target the inventory groups `ssh` and
`winssh`; `deploy.yml` and `undeploy.yml` first check the required variables in a play on `localhost`. The playbooks
return no results.

## Usage with Eclipse SLM

The capability is defined by `capability.json` in this repository. Import it in the SLM UI under *Resource Management →
Capabilities → Import* with the repository URL `https://github.com/eclipse-slm/slm-dc-docker` and a tag (e.g.
`1.1.0`); it is also part of the default capabilities the SLM imports at startup. The SLM takes the git `ref` of the
playbooks from the imported tag and replaces `${capability.version}` in the image name with it, so the playbooks of tag
`1.1.0` run in `ghcr.io/eclipse-slm/ansible-ee-docker:1.1.0`. Service Management passes `service_id`,
`docker_compose_file` and the registry credentials of the service offering.

## Usage without Eclipse SLM

The playbooks are plain Ansible playbooks. Put Linux hosts into the group `ssh` and Windows hosts reached via OpenSSH
into the group `winssh`:

```yaml
# inventory.yml
all:
  children:
    ssh:
      hosts:
        device1:
          ansible_host: 192.168.0.10
          ansible_user: admin
          # ansible_become_password: ...   (or run ansible-playbook with -K)
    winssh:
      hosts:
        win1:
          ansible_host: 192.168.0.20
          ansible_user: ansible
          ansible_shell_type: powershell
```

Extra vars for deploy / update / undeploy (install and uninstall need none):

```yaml
# vars.yml
service_id: my-service
docker_compose_file:    # the Compose file as a YAML mapping, not as a string
  services:
    web:
      image: nginx:1.27
      ports: ["8080:80"]
slm_secrets:            # optional, only for private registries
  refs:
    docker_registry_0:
      address: registry.example.com
      username: user
      password: secret
```

Get the collections and roles in one of two ways:

1. Install them locally and run the playbooks:
   ```bash
   ansible-galaxy collection install -r collections/requirements.yml
   ansible-galaxy role install -r roles/requirements.yml -p roles
   pip install -r execution-environment/requirements.txt
   ansible-playbook -i inventory.yml install.yml
   ansible-playbook -i inventory.yml deploy.yml -e @vars.yml
   ```
2. Run inside the execution environment image of the capability, which already contains them:
   ```bash
   docker run --rm -v "$PWD:/runner/project" -w /runner/project \
     -v ~/.ssh:/home/runner/.ssh:ro \
     ghcr.io/eclipse-slm/ansible-ee-docker:1.1.0 \
     ansible-playbook -i inventory.yml deploy.yml -e @vars.yml
   ```
   The image runs as user `1000:0` with home `/home/runner`; the mounted SSH key must be readable by uid 1000.

`requirements.yml` in the repository root only lists the roles of the molecule tests.

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-docker`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1`
  (ansible-core 2.22, Python 3.13; pinned via `ARG BASE_IMAGE`; the base image is versioned independently of the SLM)
  and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm-ansible-service`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-docker:X.Y.Z`, the branch `main`
builds `:main`, pull requests only build. `capability.json` references the image as
`ghcr.io/eclipse-slm/ansible-ee-docker:${capability.version}`, i.e. with the tag the capability is imported from.

ansible-core 2.22 requires **Python 3.9 or newer on the target hosts**. Supported targets are Ubuntu 22.04 / 24.04 /
26.04, Debian 12 / 13, CentOS Stream 9 / 10 and Windows 10. Debian 11 is end of life and no longer tested. Ubuntu 20.04
and 18.04 and CentOS 8 and 7 are no longer supported (system Python older than 3.9) and are no longer tested; at your own risk they can still be used with a newer
Python (e.g. built by the role `slm-ansible-role-python`) and `ansible_python_interpreter` pointing to it. Capability
versions up to 1.1.x run on the base image `ghcr.io/eclipse-slm/ansible-ee-base:1.0.0` (ansible-core 2.17, Python 3.7 or
newer on the targets).

## Tests

The playbooks are tested with molecule **in the execution environment of the capability**, i.e. with exactly the
ansible-core, collections, role `docker` and Python packages the SLM runs them with
([eclipse-slm/slm#97](https://github.com/eclipse-slm/slm/issues/97)): the test image
`ghcr.io/eclipse-slm/ansible-ee-docker:<tag>-molecule` is the execution environment plus molecule and the molecule
drivers (docker, OpenStack, vSphere), built by `.github/workflows/build-execution-environment.yml` next to the execution
environment (tag `X.Y.Z` -> `:X.Y.Z-molecule`, `main` -> `:main-molecule`, pull requests build only).

**Container tests** in GitHub Actions (scenario `molecule/container`, workflow `.github/workflows/molecule.yml` with the
shared workflow `molecule-container-test.yml` of Eclipse SLM): on every pull request, on pushes to `main`, weekly
(Monday 04:17 UTC, to detect breakage from updated distribution images) and manually. One job per platform builds a
privileged container with systemd from the official distribution image and runs (Docker in Docker: the daemon runs
inside that container)

1. `install.yml` (the `INSTALL` action) and verify: `docker-ce`, `docker-ce-cli`, `containerd.io` installed, service
   `docker` active and enabled, `docker compose` available,
2. `deploy.yml` (the `DEPLOY` action) with a compose file (`molecule/container/extra-vars.yml`: busybox web server with a
   named volume and an own network) and verify: the container of project `<service_id>` runs, answers on the published
   port 8080, volume and network exist,
3. `undeploy.yml` (the `UNDEPLOY` action) and verify: containers, volume and network removed, port closed,
4. `uninstall.yml` (the `UNINSTALL` action) and verify: packages removed, Docker apt repository removed (Debian
   family), no `dockerd` running.

`molecule/container/prepare.yml` makes the container look like a typical server: `/usr/sbin/policy-rc.d` of the
distribution images removed (it keeps the docker-ce packages from starting the daemon, which the role relies on for
Ubuntu/Debian), PyYAML and requests installed on the Debian family and packaging on CentOS (present on server/cloud
images; `deploy.yml` / `undeploy.yml` and the role need them on the target, the role does not install them there).
`/var/lib/docker` and `/var/lib/containerd` are tmpfs mounts, because the overlayfs snapshotter cannot use the
container's own overlay filesystem. Run it locally (Docker on a cgroup v2 host, the repository writable for uid 1000):

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v "$PWD:$PWD" -w "$PWD" -e MOLECULE_IMAGE=debian:13 -e MOLECULE_PLATFORM_NAME=debian13 \
  ghcr.io/eclipse-slm/ansible-ee-docker:main-molecule molecule test -s container
```

Limits of the container tests (covered by the VM tests): the daemon shares the kernel of the runner and uses tmpfs as
storage, so storage drivers, kernel modules, iptables/nftables behaviour and long-running containers are not tested;
login to private registries and Windows are not tested.

**VM tests on Jenkins** (`Jenkinsfile`, OpenStack VMs): one parallel branch per platform runs in the test image (as
root), installs only the test-only create/destroy roles of the root `requirements.yml` (`ipa-big.molecule_openstack`,
`molecule_vsphere`; nothing of the execution environment is installed at test time) and runs the molecule scenarios
`deploy-<platform>` (create the VM, install Docker, deploy) and `undeploy-<platform>` of the role `use`, then destroys
the VM (the `uninstall` entry of the test list in the `Jenkinsfile` is not executed).
Image: `ghcr.io/eclipse-slm/ansible-ee-docker:<tag>-molecule` for a tag build, `:main-molecule` for all other builds;
the job parameter / environment variable `MOLECULE_TEST_IMAGE` overrides it. Branch builds therefore use the execution
environment of `main`: a change of `execution-environment/` is tested on Jenkins only after its merge (the pull request
build of the image in GitHub Actions covers the image itself). Credentials: `OS_AUTH_URL` (Jenkins environment) and the
application credential `openstack-credentials`. Jenkins does not report its results to GitHub.

Approach and limits: `ee/README.md` (section *Molecule tests*) in
[eclipse-slm/slm-ansible-service](https://github.com/eclipse-slm/slm-ansible-service).

### Test matrix

| Operating system | GitHub Actions (containers) | Jenkins (OpenStack VMs) |
|---|---|---|
| Ubuntu 26.04 | ✓ `ubuntu:26.04` | – |
| Ubuntu 24.04 | ✓ `ubuntu:24.04` | ✓ |
| Ubuntu 22.04 | ✓ `ubuntu:22.04` | ✓ |
| Ubuntu 20.04, 18.04 | – (not supported: system Python < 3.9) | – (not supported: system Python < 3.9; scenarios remain, not run) |
| Debian 13 | ✓ `debian:13` | ✓ |
| Debian 12 | ✓ `debian:12` | ✓ |
| Debian 11 | – (end of life, systemd not reliable in containers on cgroup v2) | – (end of life; scenarios remain, not run) |
| CentOS Stream 10 | ✓ `quay.io/centos/centos:stream10` | ✓ |
| CentOS Stream 9 | ✓ `quay.io/centos/centos:stream9` | ✓ |
| CentOS 8, 7 | – (not supported: system Python < 3.9) | – (not supported: system Python < 3.9; scenarios remain, not run) |
| AlmaLinux / other RHEL compatibles | – (rejected by the role `docker`, which only accepts CentOS) | – |
| Raspbian | – | – (scenarios exist, not in the `Jenkinsfile`) |
| Windows 10 | – (no Windows containers) | – (scenarios exist, not in the `Jenkinsfile`) |

## Compatibility

| SLM version | capability version | playbook contract | notes | automated tests |
|---|---|---|---|---|
| 1.3.0 | 1.0.0 | – | executed by AWX | – |
| 1.4.0 | 1.0.5 | – | executed by AWX | – |
| 1.5.0 | 1.1.0 | 1.0 | executed by the `ansible_service` | – |
| 1.5.0 | `main` (next release) | 1.0 | executed by the `ansible_service`; ansible-core 2.22 (targets need Python >= 3.9) | containers: Ubuntu 22.04/24.04/26.04, Debian 12/13, CentOS Stream 9/10; Jenkins VMs (see [Test matrix](#test-matrix)) |

From SLM 1.5.0 on, compatibility follows the playbook contract (`playbookContract` in `capability.json`): the major
version must equal the SLM's and the minor version must not be greater than the SLM's; the SLM rejects incompatible
capabilities at import.

## Known issues

### Credential helper on Windows

````shell
Error saving credentials: error storing credentials - err: exit status 1, out: `error getting credentials - err: exit status 1, out: `A specified logon session does not exist. It may already have been terminated.
````

Discussion: https://github.com/docker/for-win/issues/9843#issuecomment-1420776498

## License

MIT, see [LICENSE](LICENSE).
