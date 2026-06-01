# ansible_role_docker-install

Installs Docker CE from the official Docker repository on Debian, Ubuntu, and Fedora.

## Requirements

- Ansible 2.14+
- Target host must have internet access to reach `download.docker.com`

## Supported Platforms

| Distribution | Minimum Version |
|---|---|
| Debian | 11 (Bullseye) |
| Ubuntu | 22.04 (Jammy) |
| Fedora | 37 |

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `docker_ce_version` | `""` | Version of `docker-ce` to install. Empty string installs the latest available. |
| `docker_arch` | auto-detected | Target architecture for the apt repository. Supports `amd64` and `arm64`. Not used on Fedora. |
| `docker_debian_deps` | see defaults | Packages installed before adding the Docker repo on Debian. |
| `docker_ubuntu_deps` | see defaults | Packages installed before adding the Docker repo on Ubuntu. |
| `docker_fedora_deps` | see defaults | Packages installed before adding the Docker repo on Fedora. |

### Pinning a specific version

Set `docker_ce_version` to the exact package version string:

```yaml
docker_ce_version: "5:26.1.4-1~debian.12~bookworm"  # Debian/Ubuntu
docker_ce_version: "26.1.4"                           # Fedora
```

Leave it empty (the default) to always install the latest release.

## Handlers

- **Start and enable Docker** — starts the Docker service and enables it on boot. Triggered automatically when Docker CE is installed or updated.

## Example Playbook

```yaml
- hosts: all
  roles:
    - role: ansible_role_docker-install

- hosts: all
  roles:
    - role: ansible_role_docker-install
      vars:
        docker_ce_version: "5:26.1.4-1~debian.12~bookworm"
```

## License

MIT
