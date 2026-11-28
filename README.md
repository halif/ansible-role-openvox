# Ansible Role: OpenVox Server

An Ansible role for installing and configuring OpenVox Server 9 on supported Ubuntu systems.

The role follows the structure and conventions of [`halif/ansible-role-puppet`](https://github.com/halif/ansible-role-puppet), adapted for OpenVox package names, repositories and configuration.

## Requirements

- Ansible >= 2.14
- Ubuntu 22.04 (Jammy)
- Ubuntu 24.04 (Noble) — tested with Molecule
- Ubuntu 26.04 (Resolute)

OpenVox Server 9 requires Java 21 or Java 25. The role installs the Java 21 headless runtime by default.

Molecule integration tests currently run on Ubuntu 24.04.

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

### Repository

```yaml
openvox_manage_repository: true
openvox_apt_update: true
openvox_repository_url: "https://apt.voxpupuli.org"
```

The role downloads and installs the matching `openvox9-release-ubuntu<version>.deb` package.

That release package configures the OpenVox APT repository and its signing key.

### Java and JVM memory

```yaml
openvox_java_package_name: "openjdk-21-jre-headless"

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

When JVM overrides are configured, the role manages the `JAVA_ARGS` variable in `/etc/default/puppetserver`.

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

The following example assumes that the role is installed from Ansible Galaxy.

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

## What the role does

1. Validates the target Ubuntu release.
2. Installs the required APT packages.
3. Configures the official OpenVox APT repository using its release package.
4. Installs the Java runtime.
5. Installs OpenVox Server. The `openvox-agent` package is installed as a package dependency.
6. Creates the OpenVox command symlink, if enabled.
7. Ensures the OpenVox configuration directory exists.
8. Configures `/etc/puppetlabs/puppet/puppet.conf`.
9. Optionally configures OpenVox Server JVM arguments.
10. Enables and starts the `puppetserver` systemd service.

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

Molecule is used for integration testing with Docker and Ubuntu 24.04.

The Molecule scenario verifies:

- OpenVox Server package installation.
- OpenVox Agent package dependency.
- Systemd service enablement and active state.
- Availability of TCP port `8140`.

The CI pipeline runs:

- `yamllint`
- `ansible-lint`
- Molecule syntax checks.
- Molecule Docker container creation.
- Molecule converge.
- Molecule verify.
- Molecule destroy.

### Local linting

Install the required tools:

```bash
python -m pip install --upgrade pip
pip install ansible-core ansible-lint yamllint
```

Run YAML linting:

```bash
yamllint -c .config/yamllint.yml .
```

Run Ansible linting:

```bash
ansible-lint -c .config/ansible-lint.yml .
```

Run Molecule tests:

```bash
molecule test
```

## License

MIT