# gotify Helm Chart
![Version: 0.11.0](https://img.shields.io/badge/Version-0.11.0-informational?style=flat-square)
[![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/gotify)](https://artifacthub.io/packages/search?repo=gotify)

From https://gotify.net/:
> Gotify a simple server for sending and receiving messages ## That's all!

## Get Repo Info

    helm repo add my-gotify https://pmoscode-helm.github.io/gotify/
    helm repo update

## Install chart

    helm install [RELEASE_NAME] my-gotify/gotify

The command deploys gotify on the Kubernetes cluster in the default configuration.

See configuration below.

See [helm install](https://helm.sh/docs/helm/helm_install/) for command documentation.

## Uninstall Chart

    helm uninstall [RELEASE_NAME]

This removes all the Kubernetes components associated with the chart and deletes the release.

See [helm uninstall](https://helm.sh/docs/helm/helm_uninstall/) for command documentation.

## Upgrading Chart

    helm upgrade [RELEASE_NAME] [CHART] --install

See [helm upgrade](https://helm.sh/docs/helm/helm_upgrade/) for command documentation.

### Upgrading to 0.9.0 (Gotify 3)

Chart version 0.9.0 switches the image to Gotify 3, which contains breaking changes. See the official [migration guide](https://gotify.net/docs/migrate-to-3) for details.

- **Backup your data first.** Gotify migrates the database on first start (tokens are stored hashed now), so a downgrade to Gotify 2 should not be expected to work without restoring the backup.
- `server.responseHeaders` must be a JSON map now, e.g. `{"Access-Control-Allow-Origin":"*"}` (previously YAML style `Access-Control-Allow-Origin: "*"`).
- `server.streamAllowedOrigins` must be a comma-separated list now, e.g. `a.example.com,b.example.com` (previously `[a.example.com, b.example.com]`).
- Set both values in a values file (`-f values.yaml`). On the command line `--set` splits on commas (escape them with `\,`) and turns `{...}` into a list, which breaks the JSON map.
- API changes affecting clients and scripts (not the chart itself):
  - application and client tokens are only shown once on creation or rotation
  - some sensitive actions require an elevated client token (otherwise `403`)
  - `paging.next` in message lists is a relative path now

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| image.pullPolicy | string | `"Always"` | pull policy |
| image.repository | string | `"gotify/server"` | repository with gotify image |
| image.tag | string | `""` | current version of the image |
| imagePullSecrets | list | `[]` | imagePullSecrets (not needed, if default image is used) |
| ingress | object | `{"annotations":{},"className":"","enabled":false,"hosts":[{"host":"chart-example.local","paths":[{"path":"/","pathType":"ImplementationSpecific"}]}],"tls":[]}` | Configure ingress |
| persistence.accessMode | string | `"ReadWriteOnce"` | accessMode |
| persistence.enabled | bool | `false` | enable persistence when true |
| persistence.size | string | `"20Gi"` | default storage size |
| persistence.storageClass | string | `""` | actual storageClass |
| server.databaseConnection | string | `""` | set connection string for mysql (gotify:secret@/gotifydb?charset=utf8&parseTime=True&loc=Local) or postgresql (host=localhost port=3306 user=gotify dbname=gotify password=secret) |
| server.databaseDialect | string | `"sqlite3"` | select database kind (sqlite3, mysql, postgres) |
| server.defaultUserName | string | `"admin"` | default user |
| server.defaultUserPassword | string | `"admin"` | default user password |
| server.maxBodyBytes | string | `""` | maximum request body size in bytes (Gotify >= 3.2). Empty uses Gotify's default (10 MiB), 0 disables the limit |
| server.passstrength | int | `10` | minimal password length |
| server.registration | bool | `false` | is user registration enabled? |
| server.responseHeaders | string | `""` | additional response headers as JSON map (Gotify >= 3), e.g. '{"Access-Control-Allow-Origin":"*","Access-Control-Allow-Methods":"GET,POST"}' |
| server.streamAllowedOrigins | string | `""` | allowed origins for the websocket stream as comma-separated list (Gotify >= 3), e.g. "a.example.com,b.example.com" |
| server.timezone | string | `"Europe/Berlin"` | server timezone |
| service.port | int | `80` |  |
| service.type | string | `"ClusterIP"` |  |
| serviceAccount.annotations | object | `{}` | add annotations to serviceAccount |
| serviceAccount.create | bool | `true` | enable serviceAccount |
| serviceAccount.name | string | `""` | name of the serviceAccount (will be generated if empty) |
| updateStrategy.type | string | `"RollingUpdate"` |  |

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| pmoscode | <info@pmoscode.de> | <https://pmoscode.de> |

## Contributing

If you want to add features or bugfixes, please open an issue (either feature or bug) and provide also an unittest (https://github.com/helm-unittest/helm-unittest).
To make things easier, you can use Taskfile (https://taskfile.dev/) to get a small shortcut for some useful commands.

You also need to copy the ".env-template" file as ".env" and configure it for your needs.

The Taskfile itself needs this tools to run the tasks:
- https://github.com/helm/chart-releaser
- https://helm.sh/docs/intro/quickstart/
- https://github.com/mbenabda/helm-local-chart-version (install it outside an GIT repo!)
- https://github.com/norwoodj/helm-docs
- https://github.com/helm-unittest/helm-unittest/
- https://github.com/pawamoy/git-changelog
