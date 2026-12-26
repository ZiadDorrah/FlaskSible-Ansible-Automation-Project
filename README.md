# FlaskSible – Ansible Automation Project

One Ansible playbook that deploys a Python web stack to Ubuntu/Debian servers. The result is a welcome page with a live visitor counter.

```
Browser ──▶ Nginx :80 ──▶ Gunicorn + Flask :8000 ──▶ Redis :6379
```

It works on one server, or on two with Redis on its own machine.

## Requirements

- **Control node:** Linux, macOS or WSL, with Ansible (`pipx install --include-deps ansible`) and SSH access to the servers.
- **Servers:** one or two Ubuntu/Debian machines with Python 3 and a user that has passwordless `sudo`. If sudo asks for a password, add `-K` to the playbook command.

## Run it

1. Put your server IPs in `inventory/hosts`. For one server, use the same IP in both groups.
2. If your SSH user is not `ubuntu`, change `remote_user` in `ansible.cfg`.
3. Test the connection, then deploy:

```bash
ansible all -m ping
```

```bash
ansible-playbook playbook.yml
```

4. Open `http://<web server IP>/` and refresh. The counter goes up by one each time.

Run the playbook again to check idempotency: the recap should show `changed=0` and `failed=0`.

## Project structure

```
.
├── ansible.cfg                       # Inventory path, remote user and SSH settings
├── inventory/
│   └── hosts                         # Server IPs in [webserver] and [database]
├── group_vars/
│   └── all.yml                       # All variables: ports, paths, page text, Redis password
├── playbook.yml                      # Maps each host group to its roles
├── docs/
│   └── screenshots/                  # Proof of a real run
└── roles/
    ├── common/
    │   └── tasks/main.yml
    ├── database/
    │   ├── handlers/main.yml         # Restart Redis
    │   ├── tasks/main.yml
    │   └── templates/
    │       └── redis.conf.j2         # Bind address, port, password, persistence
    └── webserver/
        ├── handlers/main.yml         # Restart Flask app, reload Nginx
        ├── tasks/main.yml
        └── templates/
            ├── app.py.j2             # Flask app with the visitor counter
            ├── flaskapp.service.j2   # systemd unit that runs Gunicorn
            └── nginx.conf.j2         # Reverse proxy from port 80 to Flask
```

## Roles

| Role | What it does |
| --- | --- |
| `common` | Updates apt, installs utilities, creates the `flaskapp` user and its `.ssh` directory |
| `database` | Installs Redis and deploys its configuration: bind address, port and password |
| `webserver` | Deploys the Flask app, its systemd service and the Nginx reverse proxy |

Services restart or reload through handlers, only when their configuration changes. The playbook ends by checking `/health`, which tests the whole stack without adding to the counter.

## Verification

Deployed from WSL to an Ubuntu 26.04 virtual machine.

**First run:** everything is installed and configured, with `failed=0`.

![First playbook run: ok=24, changed=18, failed=0](docs/screenshots/first-run.png)

**Second run:** nothing changes, with `changed=0` and `failed=0`.

![Second playbook run: ok=21, changed=0, failed=0](docs/screenshots/second-run.png)

**Visitor counter:** stored in Redis, it goes up on every refresh. These were taken two days apart.

| 24 December | 26 December |
| --- | --- |
| ![Visitor counter showing 3 visits](docs/screenshots/visitor-counter.png) | ![Visitor counter showing 11 visits](docs/screenshots/visitor-counter-later.png) |

## Configuration

All settings are in `group_vars/all.yml`: ports, paths, packages, page text and the Redis password.

**Redis password.** A random password is generated on the first run and saved in `.credentials/redis_password` on the control node. Git ignores that folder, so the password never reaches this repository. If you delete the file, the next run creates a new password and updates both Redis and the app.

**Two servers.** Redis then also listens on the database server's primary IP. The password is required, but traffic is not encrypted, so keep both servers on a private network and allow port 6379 only from the web server.

## Useful commands

```bash
ansible-playbook playbook.yml --check --diff   # preview changes on servers already deployed
ansible webserver -b -a "journalctl -u flaskapp -n 50"   # application logs
ansible-lint   # check the code
```
