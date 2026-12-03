# SLM Docker capability (slm-dc-docker)

Deployment capability of [Eclipse SLM](https://github.com/eclipse-slm/slm): installs / uninstalls Docker on a resource
and deploys / undeploys services described by a Docker Compose file on it.

## Description

* **Install / uninstall** use the role [`docker`](https://github.com/eclipse-slm/slm-ansible-role-docker) (version
  1.0.7, see `roles/requirements.yml`). It installs Docker from the official Docker repositories on Ubuntu, Debian,
  Raspbian and CentOS, and Docker Desktop (with WSL / Hyper-V / Containers features, Windows containers) on Windows 10;
  other distributions are rejected. Uninstall removes Docker again.
* **Deploy / update** run the role `use` of this repository: the Compose file is started as Compose project
  `<service_id>` (`community.docker.docker_compose_v2` on Linux, `docker compose up -d` in `%TEMP%\<service_id>` on
  Windows). Before, the playbook logs in to the Docker registries given as secret references and logs out afterwards
  (Linux only).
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

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/ansible-ee-base:1.0.0` (pinned via
  `ARG BASE_IMAGE`; the base image is versioned independently of the SLM) and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-docker:X.Y.Z`, the branch `main`
builds `:main`, pull requests only build. `capability.json` references the image as
`ghcr.io/eclipse-slm/ansible-ee-docker:${capability.version}`, i.e. with the tag the capability is imported from.

## Compatibility

| SLM version | capability version | playbook contract | notes |
|---|---|---|---|
| 1.3.0 | 1.0.0 | – | executed by AWX |
| 1.4.0 | 1.0.5 | – | executed by AWX |
| 1.5.0 | 1.1.0 | 1.0 | executed by the `ansible_service` |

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
