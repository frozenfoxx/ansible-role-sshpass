# ansible-role-sshpass

Ansible role to install and manage [sshpass](https://www.cyberciti.biz/faq/noninteractive-shell-script-ssh-password-provider/), the way to provide password automation for ssh based login

## Requirements

- Ansible 2.10 or higher
- Supported operating systems:
  - Debian (bullseye, bookworm)
  - Ubuntu (focal, jammy, noble)
  - Arch Linux

## Role Variables

Available variables are listed below, along with default values (see `defaults/main.yml`):

```yaml
# Automation password and username
sshpass_password: ""
sshpass_username: "root"
```

### Variable Descriptions

- `sshpass_password`: Password to use for this user (default: `''`)
- `sshpass_username`: User for sshpass (default: `root`)

## Dependencies

None

## Example Playbook

### Basic Usage

```yaml
- hosts: servers
  roles:
    - role: frozenfoxx.sshpass
```

### Custom Configuration

```yaml
- hosts: servers
  roles:
    - role: frozenfoxx.sshpass
      vars:
        sshpass_password: "big_scary_password"
        sshpass_username: "frozenfoxx"
```

## Supported Platforms

- **Debian-based**: Debian 11+, Ubuntu 20.04+
- **Arch Linux**: Current rolling release

## Tags

- `sshpass`: Applied to all tasks in this role

## License

Apache-2.0

## Author Information

This role was created by frozenfoxx at Cult of Foxx.
