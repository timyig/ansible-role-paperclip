<!--
SPDX-FileCopyrightText: 2026 Timur Yigit

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Configuring Paperclip

The [standalone play](../README.md#first-deployment) installs a Docker container and a systemd unit. Paperclip always runs in authenticated mode. Choose how to create the first administrator before you expose the service.

- For an existing HTTPS endpoint, deploy in [public mode](#first-admin-in-public-mode) and generate a one-time invitation.
- For a new server, you can [claim the instance privately](#first-admin-in-private-mode) over SSH and switch to public mode afterwards.

## Required settings and database

Provision PostgreSQL before running the role. PostgreSQL 17 works with the pinned image. Give the application user ownership of its database so Paperclip can run migrations at startup. The role connects to an existing database and never creates or deletes it.

Set these variables in the inventory. Keep the three secret values in Ansible Vault. Generate each signing secret separately with `openssl rand -hex 32`. Each must be a single line of at least 32 characters. Keep the same values across deployments.

```yaml
paperclip_hostname: paperclip.example.org
paperclip_public_url: https://paperclip.example.org
paperclip_database_hostname: postgres
paperclip_database_port: 5432
paperclip_database_name: paperclip
paperclip_database_username: paperclip
paperclip_database_password: "{{ vault_paperclip_database_password }}"
paperclip_auth_secret: "{{ vault_paperclip_auth_secret }}"
paperclip_tool_action_signing_secret: "{{ vault_paperclip_tool_action_signing_secret }}"
paperclip_container_additional_networks_custom: [postgres]
```

Here `postgres` is both the database container's DNS name and the name of its existing Docker network. Adjust them independently. For a database outside Docker, use its reachable hostname and omit the extra database network. Supply the original password. The role URL-encodes the credentials and database name. The default `paperclip_database_sslmode` is `disable`. Set it to match your database's TLS requirements.

Set `paperclip_public_url` to the exact browser origin, including any nonstandard port, without a path or trailing slash. It defaults to `https://{{ paperclip_hostname }}`. Public mode requires HTTPS. The default UID and GID are both 1000. The role mounts the host's `paperclip_data_path` at `/paperclip` inside the container.

## Traefik

The role publishes no host port by default. Attach Paperclip to the same existing network as Traefik. Keep any database network in the list too.

```yaml
paperclip_container_additional_networks_custom: [postgres, traefik]
paperclip_container_labels_traefik_enabled: true
paperclip_container_labels_traefik_docker_network: traefik
paperclip_container_labels_traefik_entrypoints: web-secure
paperclip_container_labels_traefik_tls_certResolver: default
```

The router matches `paperclip_hostname` and forwards to container port 3100. Set `paperclip_container_labels_traefik_tls_certResolver: ""` to omit the resolver label when certificates are managed elsewhere. An entrypoint named `web` defaults to HTTP. Other entrypoints default to TLS. Override `paperclip_container_labels_traefik_tls` if needed. If public mode uses an internal HTTP hop to Traefik, terminate HTTPS at the outer proxy and keep the HTTPS browser origin.

## First admin in public mode

Paperclip disables browser claims in public mode. The server reads its settings from the environment, but the bundled bootstrap CLI also requires a configuration file. Run this command on the Docker host. Replace the container name `paperclip` if you changed `paperclip_identifier`. The temporary file exists only for this CLI invocation. Leave the server's data directory free of `config.json`.

```sh
docker exec -i -w /app paperclip sh -se <<'BOOTSTRAP'
dir=$(mktemp -d)
trap 'rm -rf -- "$dir"' EXIT
cat > "$dir/config.json" <<'JSON'
{
  "$meta": {"version": 1, "updatedAt": "2026-01-01T00:00:00Z", "source": "onboard"},
  "database": {"mode": "postgres"},
  "logging": {"mode": "file"},
  "server": {"deploymentMode": "authenticated"},
  "telemetry": {}
}
JSON
node cli/node_modules/tsx/dist/cli.mjs cli/src/index.ts auth bootstrap-ceo --config "$dir/config.json"
BOOTSTRAP
```

1. Look for an invite URL in the output. **Keep the URL private.** It works once and expires in 72 hours.
2. Open the configured HTTPS origin and sign up with the intended administrator account.
3. Open the invitation URL in that signed-in browser and accept the invitation to become the first instance administrator.

## First admin in private mode

For a server reachable from the internet, restrict access to loopback during setup. Apply these overrides to the database settings above.

```yaml
paperclip_hostname: localhost
paperclip_public_url: http://localhost:3100
paperclip_deployment_exposure: private
paperclip_container_labels_traefik_enabled: false
paperclip_container_http_host_bind_port: "127.0.0.1:3100"
```

Run `ssh -L 3100:127.0.0.1:3100 your-server` from the workstation. Open `http://localhost:3100`, sign up, and choose **Claim this instance**. If the local end of the tunnel uses another port, include that port in `paperclip_public_url`.

### Direct access on a trusted VM network

To skip SSH forwarding, replace `192.0.2.10` in all three places with the VM address and open the resulting `paperclip_public_url`.

```yaml
paperclip_hostname: "192.0.2.10"
paperclip_public_url: "http://192.0.2.10:3100"
paperclip_deployment_exposure: private
paperclip_container_labels_traefik_enabled: false
paperclip_container_http_host_bind_port: "192.0.2.10:3100"
```

**HTTP traffic, including sign-in details, is unencrypted. Anyone who can reach the address can sign up and claim a fresh private instance until the first administrator claims it.** Restrict access to the intended administrator, then sign up and choose **Claim this instance**.

### Switch to public mode after claiming

Restore the public hostname and HTTPS origin. Set `paperclip_deployment_exposure: public`, clear `paperclip_container_http_host_bind_port` to `""`, and apply the [Traefik settings](#traefik). Rerun the role with the same database, data path and secrets. The existing admin can now sign in at the public origin.

## Telemetry and environment

Paperclip enables telemetry upstream. The role sets `PAPERCLIP_TELEMETRY_DISABLED=1` by default. Set `paperclip_environment_variable_telemetry_disabled: false` to omit it.

Use one `KEY=value` per line for additional environment variables. The role includes the browser origin in `BETTER_AUTH_TRUSTED_ORIGINS` to handle loopback ports correctly. An explicit assignment replaces the whole list, so include the browser origin yourself. Other role-managed keys are reserved.

```yaml
paperclip_environment_variables_additional_variables: |
  TZ=UTC
  BETTER_AUTH_TRUSTED_ORIGINS=https://paperclip.example.org,https://other.example.org
```

## Docker and systemd options

The role combines each integration-provided `_auto` list with your `_custom` list. Extra labels also work when Traefik is disabled. Extra mounts supplement the data mount. Use `src` and `dst` for each mount. An absolute source path selects a bind mount and a name selects a Docker volume, unless you specify `type`.

```yaml
paperclip_container_labels_additional_labels_custom:
  - "org.example.service=paperclip"
paperclip_container_extra_arguments_custom:
  - "--init"
paperclip_container_additional_volumes_custom:
  - src: /srv/reference
    dst: /reference
    options: readonly
paperclip_systemd_wanted_services_list_custom:
  - network-online.target
```

Standalone runs start and restart the service. When MASH manages the unit, set `paperclip_manage_service: false` and use the role's `paperclip_restart_necessary` result. Review the [complete defaults](../defaults/main.yml) for network and dependency settings.

## Backups and upgrades

1. Stop writes while taking a consistent PostgreSQL backup and a copy of the entire host data directory (default `/paperclip/data`), including the local secrets key. Keep the Vault credentials with your recovery materials. Back up any additional writable mounts separately.
2. Review the upstream changes and set `paperclip_version` to the desired image tag. Rerun the role. A changed image or configuration triggers container replacement.
3. Check `/api/health` at the configured origin for `"status":"ok"`, then verify sign-in. Read the attached container's output with `journalctl -u paperclip`. Docker's separate log driver is disabled.
4. For recovery, restore the matching database backup, data directory and secrets together with the original image version. Preserve the configured UID and GID.

## Uninstall

Set `paperclip_enabled: false` and rerun the play with the same identifier and paths. If using tags, select `setup-paperclip` or `setup-all`. With no unit present the role skips removal. Otherwise it stops and disables the service, removes its unit, generated files and role-owned bridge, then removes only empty application directories. The database, external networks and nonempty data directories remain. The role reports retained application data in the MASH runtime messages.
