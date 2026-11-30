# Ansible Role: OpenVox Server

[![CI](https://github.com/halif/ansible-role-openvox/actions/workflows/ci.yml/badge.svg)](https://github.com/halif/ansible-role-openvox/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/halif/ansible-role-openvox)](LICENSE)
![Ansible](https://img.shields.io/badge/Ansible-%E2%89%A5%202.14-EE0000?logo=ansible&logoColor=white)
![OpenVox](https://img.shields.io/badge/OpenVox-9.x-6A4C93)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20tested-E95420?logo=ubuntu&logoColor=white)
![Rocky Linux](https://img.shields.io/badge/Rocky%20Linux-9%20tested-10B981?logo=rockylinux&logoColor=white)
![SLES](https://img.shields.io/badge/SLES-15%20tested-73BA25?logo=suse&logoColor=white)

An Ansible role for installing and configuring OpenVox Server 9 on supported Ubuntu, Enterprise Linux, and SUSE Linux Enterprise Server systems.

The role follows the structure and conventions of [`halif/ansible-role-puppet`](https://github.com/halif/ansible-role-puppet) and configures the appropriate package repository and package manager for each supported OS family.

## Requirements and supported platforms

- Ansible >= 2.14
- OpenVox Server 9 requires Java 21 or Java 25. The role installs Java 21 by default.
- SLES 15 hosts must have a supported Python interpreter available to Ansible. The Molecule scenario uses Python 3.11 at `/usr/bin/python3.11`.
- SLES targets require the `community.general` collection on the Ansible controller for the Zypper package backend.

### Supported platforms

| OS family | Distribution / versions | Package manager | Role support |
|---|---|---|---|
| Debian | Ubuntu 22.04 (Jammy), 24.04 (Noble), 26.04 (Resolute) | APT | Supported |
| RedHat | Enterprise Linux 8, 9, 10 (including compatible distributions) | DNF/YUM | Supported |
| SUSE | SUSE Linux Enterprise Server 15 | Zypper | Supported |

### Molecule-tested platforms

| Operating system | Version | Molecule scenario | CI job |
|---|---|---|---|
| Ubuntu | 24.04 | `default` | Molecule / Ubuntu 24.04 |
| Rocky Linux | 9 | `rocky` | Molecule / Rocky Linux 9 |
| SUSE Linux Enterprise Server | 15 | `sles` | Molecule / SLES 15 |

Only the platforms in the Molecule-tested table are currently exercised by the CI integration tests. Ubuntu 22.04, Ubuntu 26.04, and other Enterprise Linux major versions are allowed by the role's OS validation but are not part of the current Molecule matrix.

**Note:** The current SUSE implementation targets SLES 15. openSUSE Leap and openSUSE Tumbleweed are not currently enabled by the role's OS validation and are not covered by the Molecule tests.

## Role variables

### OpenVox version and packages

```yaml
openvox_version: "9"
openvox_server_package_name: "openvox-server"
openvox_server_service_name: "puppetserver"
```

### Server identity and configuration

```yaml
openvox_server_certname: "puppet"
openvox_environment: "production"

openvox_conf_dir: "/etc/puppetlabs/puppet"
openvox_conf_file: "/etc/puppetlabs/puppet/puppet.conf"
```

The `openvox_server_certname` must resolve to the server from managed agents and must be present in the server certificate. OpenVox 9 agents must have their `server` setting configured explicitly.

### Repository configuration

```yaml
openvox_manage_repository: true
openvox_apt_update: true
openvox_dnf_update: true
openvox_zypper_update: true

openvox_apt_repository_url: "https://apt.voxpupuli.org"
openvox_yum_repository_url: "https://yum.voxpupuli.org"
```

The role selects the matching release package automatically:

- Ubuntu: `openvox9-release-ubuntu<version>.deb`
- Enterprise Linux: `openvox9-release-el-<major>.noarch.rpm`
- SLES: `openvox9-release-sles-<major>.noarch.rpm`

For RPM-based systems, the role imports the official OpenVox repository GPG key from `https://yum.voxpupuli.org/GPG-KEY-openvox.pub` before installing the release package. GPG signature checking remains enabled.

On SLES, the role refreshes repository metadata using Zypper. The `openvox_zypper_update` variable controls this refresh.

### Java and JVM memory

```yaml
openvox_java_package_name: ""
openvox_server_java_min_heap: ""
openvox_server_java_max_heap: ""
openvox_server_java_extra_args: []
```

When `openvox_java_package_name` is empty, the role selects a package based on the detected OS family:

| OS family | Default Java package |
|---|---|
| Debian | `openjdk-21-jre-headless` |
| RedHat | `java-21-openjdk-headless` |
| SUSE | `java-21-openjdk-headless` |

Set `openvox_java_package_name` to override the selected package.

To override the JVM heap:

```yaml
openvox_server_java_min_heap: "512m"
openvox_server_java_max_heap: "1024m"
```

Additional JVM arguments can be supplied as a list through `openvox_server_java_extra_args`.

When JVM overrides are configured, the role manages only the `JAVA_ARGS` setting in the OS-specific environment file:

| OS family | JVM environment file |
|---|---|
| Debian | `/etc/default/puppetserver` |
| RedHat | `/etc/sysconfig/puppetserver` |
| SUSE | `/etc/sysconfig/puppetserver` |

By default, the role leaves the package-provided JVM arguments unchanged.

### Puppet/OpenVox command symlink

```yaml
openvox_manage_command_symlink: true
openvox_command_symlink: "/usr/local/bin/puppet"
openvox_command_path: "/opt/puppetlabs/bin/puppet"
```

The role optionally creates a symlink from `/usr/local/bin/puppet` to `/opt/puppetlabs/bin/puppet`. Set `openvox_manage_command_symlink: false` to disable it.

## Example playbook

The following example assumes that the role is available in the Ansible roles path:

```yaml
---
- name: Install OpenVox Server
  hosts: openvox_servers
  become: true

  roles:
    - role: halif.openvox_server
      vars:
        openvox_server_certname: "puppet.example.org"
        openvox_environment: "production"
        openvox_server_java_min_heap: "512m"
        openvox_server_java_max_heap: "2048m"
```

For SLES 15, make sure Python 3.11 is installed on the managed host and select it in inventory:

```yaml
openvox_sles_servers:
  hosts:
    puppet-sles.example.org:
      ansible_python_interpreter: /usr/bin/python3.11
```

## What the role does

1. Validates the target operating system and supported release.
2. Configures the official OpenVox package repository:
   - APT on Ubuntu.
   - YUM/DNF on Enterprise Linux.
   - Zypper on SLES.
3. Imports the official OpenVox GPG key on RPM-based systems.
4. Installs the Java runtime.
5. Installs OpenVox Server. The `openvox-agent` package is installed as a package dependency.
6. Creates the OpenVox command symlink, if enabled.
7. Configures `/etc/puppetlabs/puppet/puppet.conf`.
8. Optionally configures OpenVox Server JVM arguments.
9. Enables and starts the `puppetserver` systemd service.

## OpenVox configuration

The generated `puppet.conf` contains the following default configuration:

```ini
[main]
certname = puppet
server = puppet
environment = production
runinterval = 30m

[server]
vardir = /opt/puppetlabs/server/data/puppetserver
logdir = /var/log/puppetlabs/puppetserver
rundir = /var/run/puppetlabs/puppetserver
ssldir = /etc/puppetlabs/puppet/ssl
```

The `certname` and `environment` values can be customized using role variables.

OpenVox Server listens on TCP port `8140` by default. Port and firewall configuration are intentionally left to the host or infrastructure role.

## Migration from Puppet Server

OpenVox uses the `/etc/puppetlabs/` configuration tree and the `puppetserver` systemd service name.

Do not run Puppet Server and OpenVox Server packages side by side on the same host. Before migrating an existing server:

- Back up `/etc/puppetlabs/`.
- Back up `/opt/puppetlabs/server/data/`.
- Review installed Puppet packages and package conflicts.
- Review existing configuration and certificates.
- Plan the migration and service restart.

This role does not automatically purge legacy Puppet packages or perform a complete migration cleanup.

## Dependencies

The `community.general` collection is required on the Ansible controller when managing SLES hosts because the Zypper package backend is provided by that collection and is not included in `ansible-core`.

Install the role's Ansible collection requirements with:

```bash
ansible-galaxy collection install -r requirements.yml
```

The `community.docker` collection is additionally required for Molecule's Docker driver during integration testing; it is listed in the individual Molecule scenario requirements.

## Testing

Molecule integration tests use Docker and run as three independent GitHub Actions jobs:

- `default`: Ubuntu 24.04
- `rocky`: Rocky Linux 9
- `sles`: SUSE Linux Enterprise Server 15

The CI workflow runs a separate Lint job (`yamllint` and `ansible-lint`) followed by the three independent platform jobs. Each platform job runs its Molecule lifecycle: dependency installation, destroy of any previous instance, syntax validation, container creation, converge, verify, and final destroy.

Verification checks the installed OpenVox Server and Agent packages, generated configuration file, enabled and active systemd service, and TCP port `8140`.

### Local linting

```bash
python -m pip install --upgrade pip
pip install ansible-core ansible-lint yamllint molecule "molecule-plugins[docker]"

ansible-galaxy collection install -r requirements.yml
ansible-galaxy collection install -r molecule/default/requirements.yml
ansible-galaxy collection install -r molecule/rocky/requirements.yml
ansible-galaxy collection install -r molecule/sles/requirements.yml

yamllint -c .config/yamllint.yml .
ansible-lint -c .config/ansible-lint.yml .
```

Run the Molecule scenarios individually:

```bash
molecule test -s default  # Ubuntu 24.04
molecule test -s rocky    # Rocky Linux 9
molecule test -s sles     # SLES 15
```

## License

MIT
