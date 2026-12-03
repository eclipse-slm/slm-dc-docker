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