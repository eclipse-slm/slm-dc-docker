# Ansible Collection - fabos.docker

The collection provides playbooks for installing and uninstalling of docker on a target host (see "setup" role) and 
deploying and undeploying of container based on docker-compose files (see "use" role).

The playbooks follow the contract of the SLM `ansible_service` (see `docs/development/playbook-migration.md` in the SLM
repository): they target the inventory groups `ssh` / `winssh` (not `all`, which includes `localhost`), receive the
credentials of the docker registries as `slm_secrets.refs.docker_registry_<i>` (`address`, `username`, `password`) and
install nothing at runtime. Collections and roles are listed in `collections/requirements.yml` and
`roles/requirements.yml`; they are baked into the image `ghcr.io/eclipse-slm/ansible-ee-docker`.

# Issue

## Credential Helper
````shell
Error saving credentials: error storing credentials - err: exit status 1, out: `error getting credentials - err: exit status 1, out: `A specified logon session does not exist. It may already have been terminated.
````

Discussion:
https://github.com/docker/for-win/issues/9843#issuecomment-1420776498

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-docker`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/ansible-ee-base` (pinned via
  `ARG BASE_IMAGE`) and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-docker:X.Y.Z`, the branch `main` builds
`:main`, pull requests only build. The capability definition (`capability.json`) references the image and the git
`ref` of the playbooks with the same tag, e.g. `ghcr.io/eclipse-slm/ansible-ee-docker:1.1.0` and `1.1.0`.
