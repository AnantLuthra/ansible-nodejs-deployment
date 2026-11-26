# Node.js App Deployment with Ansible

An Ansible playbook for preparing a Linux web server and deploying a packaged Node.js application. It installs Node.js and npm, creates a dedicated application user, unpacks the application archive, installs its npm dependencies, and starts the server.

## Requirements

- Ansible installed on the control machine
- The `community.general` collection, for the `npm` module
- SSH access to the target host
- A Debian/Ubuntu target with `apt` and Python 3
- A Node.js application archive available on the control machine

Install the required collection if needed:

```bash
ansible-galaxy collection install community.general
```

## Configuration

### Inventory

Create a local `hosts` file (it is ignored by Git) with the target under the `webserver` group and configure the SSH user, private-key path, and Python interpreter. For example:

```ini
[webserver]
<server-ip-or-hostname>

[webserver:vars]
ansible_user=<ssh-user>
ansible_ssh_private_key_file=<path-to-private-key>
ansible_python_interpreter=/usr/bin/python3
```

Ensure the SSH user can perform the initial package and user-management tasks.

Do not commit private keys, passwords, or other credentials. Use a protected local inventory or Ansible Vault for sensitive values.

### Variables

Edit `my-vars.yaml`:

| Variable | Purpose |
| --- | --- |
| `app_name` | Application archive name prefix |
| `app_version` | Application archive version |
| `app_tar_file` | Path to the application `.tgz` archive on the control machine |
| `app_dest` | Directory on the target where the archive is unpacked |
| `user_name` | Linux user that owns/runs the deployed application |

The archive should unpack into `{{ app_dest }}/package`, with its npm package metadata there. The playbook installs dependencies from that directory and runs `node server` from `{{ app_dest }}/package/app`.

## Run

From this directory:

```bash
ansible-playbook -i hosts deploy-node.yaml
```

The playbook connects to the configured host, installs Node.js and npm, creates the application user, unpacks the archive, installs dependencies, and starts the application asynchronously.

## Notes

- `ansible.cfg` currently disables SSH host-key checking. For production use, enable host-key verification and validate the target host key.
- The final task displays matching Node.js processes as a basic status check; it is not a health check or process supervisor.
