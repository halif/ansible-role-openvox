# Ansible Role: OpenVox Server

[![CI](https://github.com/halif/ansible-role-openvox/actions/workflows/ci.yml/badge.svg)](https://github.com/halif/ansible-role-openvox/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/halif/ansible-role-openvox)](LICENSE)
![Ansible](https://img.shields.io/badge/Ansible-%E2%89%A5%202.14-EE0000?logo=ansible&logoColor=white)
![OpenVox](https://img.shields.io/badge/OpenVox-9.x-6A4C93)

![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20tested-E95420?logo=ubuntu&logoColor=white)
![Rocky Linux](https://img.shields.io/badge/Rocky%20Linux-9%20tested-10B981?logo=rockylinux&logoColor=white)

An Ansible role for installing and configuring OpenVox Server 9 on supported Linux systems.

The role follows the structure and conventions of [`halif/ansible-role-puppet`](https://github.com/halif/ansible-role-puppet), adapted for OpenVox package names, repositories and configuration.

The role supports Ubuntu and Rocky Linux, using APT and DNF package managers respectively.

## Requirements

- Ansible >= 2.14
- Ubuntu 22.04 (Jammy)
- Ubuntu 24.04 (Noble)
- Ubuntu 26.04 (Resolute)
- Rocky Linux 9

### Tested platforms

The following platforms are covered by Molecule integration tests in GitHub Actions:

| Operating system | Version | Package manager | Status |
|---|---|---|---|
| Ubuntu | 24.04 | APT | Tested |
| Rocky Linux | 9 | DNF | Tested |

Other listed Ubuntu releases are supported by the role but are not currently included in the Molecule test matrix.

OpenVox Server 9 requires Java 21 or Java 25. The role installs the Java 21 headless runtime by default, using the appropriate package for the target operating system.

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

The `openvox_server_certname` must resolve to the server from managed agents and must be present in the server certificate.

OpenVox 9 agents must have their `server` setting configured explicitly. They no longer fall back to a host named `puppet`.

This role configures OpenVox Server only. It does not configure managed agent nodes.

The `server` setting must be configured explicitly on every managed agent.

### APT repository (Ubuntu)

```yaml
openvox_manage_repository: true
openvox_apt_update: true
openvox_repository_url: "https://apt.voxpupuli.org"
```

The role downloads and installs the matching `openvox9-release-ubuntu<version>.deb` package.

The release package configures the OpenVox APT repository and its signing key.

### DNF repository (Rocky Linux)

```yaml
openvox_manage_repository: true
openvox_dnf_update: true
openvox_yum_repository_url: "https://yum.voxpupuli.org"
```

The role downloads and installs the matching OpenVox EL release RPM package.

Before installing the repository package, the role imports the official OpenVox GPG public key from the repository:

```text
https://yum.voxpupuli.org/GPG-KEY-openvox.pub
```

The GPG key is imported automatically using Ansible's `rpm_key` module.

RPM signature verification remains enabled during package installation.

No GPG fingerprint is hardcoded in the role defaults.

### Java and JVM memory

```yaml
openvox_server_java_min_heap: ""
openvox_server_java_max_heap: ""
openvox_server_java_extra_args: []
```

To override the JVM heap:

```yaml
openvox_server_java_min_heap: "512m"
openvox_server_java_max_heap: "1024m"
```

Additional JVM arguments can be supplied as a list.

When JVM overrides are configured, the role manages the `JAVA_ARGS` variable in the package-specific configuration file:

| Operating system | JVM configuration file |
|---|---|
| Ubuntu | `/etc/default/puppetserver` |
| Rocky Linux | `/etc/sysconfig/puppetserver` |

Other package-managed settings are left unchanged.

By default, the role does not modify the package's JVM arguments.

### Puppet/OpenVox command symlink

```yaml
openvox_manage_command_symlink: true
openvox_command_symlink: "/usr/local/bin/puppet"
openvox_command_path: "/opt/puppetlabs/bin/puppet"
```

The role optionally creates a symlink from `/usr/local/bin/puppet` to `/opt/puppetlabs/bin/puppet`.

To disable it:

```yaml
openvox_manage_command_symlink: false
```

## Example Playbook

The following example assumes that the role is available in the Ansible roles path.

```yaml
---
- name: Install OpenVox Server
  hosts: openvox_servers
  become: true

  roles:
    - role: openvox_server
      vars:
        openvox_server_certname: "puppet.example.org"
        openvox_environment: "production"
        openvox_server_java_min_heap: "512m"
        openvox_server_java_max_heap: "2048m"
```

## What the role does

The role performs the following operations:

1. Validates the target operating system and supported release.
2. Installs the required system packages.
3. Configures the appropriate OpenVox package repository:
    - APT repository on Ubuntu.
    - DNF repository on Rocky Linux.
4. Imports the official OpenVox GPG key on RPM-based systems.
5. Updates the package manager cache.
6. Installs the Java runtime.
7. Installs OpenVox Server. The `openvox-agent` package is installed as a package dependency.
8. Creates the OpenVox command symlink, if enabled.
9. Ensures the OpenVox configuration directory exists.
10. Configures `/etc/puppetlabs/puppet/puppet.conf`.
11. Optionally configures OpenVox Server JVM arguments.
12. Enables and starts the `puppetserver` systemd service.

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

OpenVox Server uses the same configuration directory on both supported operating system families:

```text
/etc/puppetlabs/puppet/
```

OpenVox Server listens on TCP port `8140` by default.

Port and firewall configuration are intentionally left to the host or infrastructure role.

## Migration from Puppet Server

OpenVox uses the `/etc/puppetlabs/` configuration tree and the `puppetserver` systemd service name.

Do not run Puppet Server and OpenVox Server packages side by side on the same host.

Before migrating an existing server:

- Back up `/etc/puppetlabs/`.
- Back up `/opt/puppetlabs/server/data/`.
- Review installed Puppet packages and package conflicts.
- Review existing configuration and certificates.
- Plan the migration and service restart.

This role does not automatically purge legacy Puppet packages or perform a complete migration cleanup.

## Testing

Molecule is used for integration testing with Docker.

The CI pipeline runs independent Molecule scenarios for Ubuntu and Rocky Linux.

### Test matrix

| Job | Operating system | Docker image | Scenario |
|---|---|---|---|
| Molecule / Ubuntu 24.04 | Ubuntu 24.04 | Ubuntu 24.04 | `default` |
| Molecule / Rocky Linux 9 | Rocky Linux 9 | Rocky Linux 9 | `rocky` |

Each platform is tested in a separate GitHub Actions job.

### CI pipeline

The GitHub Actions workflow performs the following checks:

**Lint job**

- `yamllint`
- `ansible-lint`

**Molecule / Ubuntu 24.04 job**

- Molecule dependency installation.
- Molecule syntax validation.
- Docker image build and container creation.
- OpenVox Server installation and configuration.
- Service and port verification.
- Container cleanup.

**Molecule / Rocky Linux 9 job**

- Molecule dependency installation.
- Molecule syntax validation.
- Docker image build and container creation.
- OpenVox Server installation and configuration using DNF.
- GPG repository key import and RPM package installation.
- Service and port verification.
- Container cleanup.

Both Molecule scenarios use Docker containers with systemd enabled.

### Local testing

Install the required Python packages:

```bash
python -m pip install --upgrade pip
pip install ansible-core molecule "molecule-plugins[docker]" ansible-lint yamllint
```

Install the required Ansible collection:

```bash
ansible-galaxy collection install community.docker
```

Run YAML linting:

```bash
yamllint -c .config/yamllint.yml .
```

Run Ansible linting:

```bash
ansible-lint -c .config/ansible-lint.yml .
```

Run Ubuntu Molecule tests:

```bash
molecule test -s default
```

Run Rocky Linux Molecule tests:

```bash
molecule test -s rocky
```

## License

MIT