<!--
SPDX-FileCopyrightText: 2026 Timur Yigit

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Ansible role for Paperclip

Run the [Paperclip](https://github.com/paperclipai/paperclip) server in Docker, managed by systemd. The role pins the upstream image to `ghcr.io/paperclipai/paperclip:2026.1221.0`, runs it as UID/GID 1000, and mounts persistent storage at `/paperclip`. The role accepts a PostgreSQL connection and can register the web UI with Traefik.

See [Configuring Paperclip](docs/configuring-paperclip.md) for deployment options, first-admin setup and recovery.

## Requirements

Use a Linux amd64 or arm64 host with Docker Engine, systemd, Python and a PostgreSQL database owned by the application user. Upstream's full-stack example uses PostgreSQL 17. On the controller, use Ansible Core 2.16 or later. Run the role with privilege escalation on the target.

## First deployment

Add this checkout to your roles path under the name `paperclip`. Create a database and database user named `paperclip`. Store the database password and two independent signing secrets in Ansible Vault. Generate each signing secret once with `openssl rand -hex 32` and keep it across upgrades.

For an initial deployment on a server with PostgreSQL in an existing Docker network named `postgres`, use this play.

```yaml
---
- name: Deploy Paperclip
  hosts: paperclip_servers
  become: true
  roles:
    - role: paperclip
      paperclip_hostname: localhost
      paperclip_public_url: http://localhost:3100
      paperclip_deployment_exposure: private
      paperclip_container_labels_traefik_enabled: false
      paperclip_container_http_host_bind_port: "127.0.0.1:3100"
      paperclip_database_hostname: postgres
      paperclip_container_additional_networks_custom: [postgres]
      paperclip_database_password: "{{ vault_paperclip_database_password }}"
      paperclip_auth_secret: "{{ vault_paperclip_auth_secret }}"
      paperclip_tool_action_signing_secret: "{{ vault_paperclip_tool_action_signing_secret }}"
```

Connect from your workstation with `ssh -L 3100:127.0.0.1:3100 your-server`, open `http://localhost:3100`, sign up, and choose **Claim this instance**. Keep the route restricted to the intended administrator during this step. Paperclip allows the first signed-in user to claim a fresh instance in private mode.

### Direct access on a trusted network

On a trusted VM network you can skip the tunnel. Replace the following settings in the play and substitute the VM's IP for `192.0.2.10`. Open `http://192.0.2.10:3100` using that same IP.

```yaml
paperclip_hostname: "192.0.2.10"
paperclip_public_url: "http://192.0.2.10:3100"
paperclip_deployment_exposure: private
paperclip_container_labels_traefik_enabled: false
paperclip_container_http_host_bind_port: "192.0.2.10:3100"
```

**HTTP traffic is unencrypted. Anyone who can reach the address can sign up and claim a fresh private instance until the first admin claims it.** Restrict access during setup.

### Browser origin

If you use a different local port, set `paperclip_public_url` to the exact origin you open in the browser. The role adds it to Better Auth's trusted origins because Paperclip rewrites loopback URLs to its internal port. If you override `BETTER_AUTH_TRUSTED_ORIGINS`, include that origin in your comma-separated list. Supply extra variables as one `KEY=value` per line.

```yaml
paperclip_environment_variables_additional_variables: |
  TZ=UTC
  BETTER_AUTH_TRUSTED_ORIGINS=http://localhost:3100,https://paperclip.example.org
```

### Public deployment

After a private claim, assign the intended HTTPS origin and rerun the role. For Traefik on an existing network named `traefik`, replace the corresponding values in the play with these settings.

```yaml
paperclip_hostname: paperclip.example.org
paperclip_public_url: https://paperclip.example.org
paperclip_deployment_exposure: public
paperclip_container_http_host_bind_port: ""
paperclip_container_labels_traefik_enabled: true
paperclip_container_labels_traefik_docker_network: traefik
paperclip_container_additional_networks_custom: [postgres, traefik]
```

You can also start in public mode, the role default. Browser claims are disabled there. Run the [bundled CLI with a temporary configuration](docs/configuring-paperclip.md#first-admin-in-public-mode) on the Docker host. Keep the one-time invite URL private. Sign up, then open the URL in the same browser within 72 hours to become the first admin.

The default router uses the `web-secure` entrypoint and the `default` certificate resolver. Set `paperclip_container_labels_traefik_tls_certResolver` to an empty string to omit the resolver label. The `web` entrypoint defaults to HTTP. A private instance can stay on loopback. Configure agent accounts and credentials in Paperclip after sign-in. [Upstream Docker guide](https://github.com/paperclipai/paperclip/blob/v2026.1221.0/doc/DOCKER.md)

## Operations

- The role disables telemetry by default. Set `paperclip_environment_variable_telemetry_disabled: false` to use the upstream default.
- Check readiness with `curl --fail http://localhost:3100/api/health` during bootstrap. The ready response contains `"status":"ok"`. Inspect service logs with `journalctl -u paperclip.service`.
- Back up PostgreSQL and the entire `paperclip_data_path` (default `/paperclip/data` on the host), including the local secrets key. Keep the signing secrets with the recovery credentials.
- To upgrade, set `paperclip_version` and rerun the role after backing up. The role recreates the container when the image or configuration changes.
- To disable the instance, set `paperclip_enabled: false` and run the play again. This removes the unit, generated configuration, role-owned network and empty directories. It preserves application data and the database.
- For MASH integration, set `paperclip_manage_service: false` to delegate startup and restarts to the playbook's systemd service manager. The role exports `paperclip_restart_necessary`. The standalone default manages the service directly.

See [the role defaults](defaults/main.yml) for variable names, database TLS settings, optional environment entries and network settings.

## Local integration test

From this checkout, target one disposable Linux VM with Docker and systemd.

```sh
export ANSIBLE_ROLES_PATH="$(dirname "$PWD")"
ansible-playbook -i 'test-vm,' tests/smoke.yml
```

The test checks authenticated health and verifies that reapplying the role keeps the same container. It signs up the first administrator, claims the instance, and checks the administrator's ID in PostgreSQL. A configuration change replaces the container. The test reuses the original session cookie and checks a file on the data mount. After uninstall, it verifies that the file and administrator row remain before deleting the test fixtures.

The test publishes only to the VM's loopback interface on port 18131. Override `paperclip_test_port` if needed.

## License and credits

This role is licensed under [AGPL-3.0-or-later](LICENSE). The defaults, tasks, templates and development tools build on the [MASH Docmost role at a447dff](https://github.com/mother-of-all-self-hosting/ansible-role-docmost/tree/a447dfffe06645c826c2b50eed46777b9f1c5275). Derived files retain their upstream SPDX notices alongside the Paperclip attribution. [REUSE.toml](REUSE.toml) identifies the configuration files distributed under CC0-1.0.
