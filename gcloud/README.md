# gcloud plugin

[Google Cloud CLI](https://cloud.google.com/sdk/gcloud) plugin for
[proto](https://github.com/moonrepo/proto).

## Installation

gcloud is not built into proto, so register this plugin, pin a version, then install:

```shell
proto plugin add gcloud "https://raw.githubusercontent.com/Genesis-Embodied-AI/proto-plugins/main/gcloud/plugin.toml"
proto pin gcloud latest --resolve
proto install gcloud
```

Only the Linux archives bundle Python. On macOS and Windows, gcloud runs on a `python3`
from `PATH`, or on the interpreter `CLOUDSDK_PYTHON` points to.

gcloud is reachable through its proto shim only: the plugin creates no link in
`~/.proto/bin`, as the Windows launcher can't run from there.

## Bumping to a new release

Google does not publish a version index proto can read, so `plugin.toml` carries an
explicit `resolve.versions` list. Add the new release there before pinning it anywhere:

```shell
curl -s https://dl.google.com/dl/cloudsdk/channels/rapid/components-2.json | jq -r .version   # latest version
```

Releases are announced in the [Google Cloud CLI release
notes](https://cloud.google.com/sdk/docs/release-notes).
