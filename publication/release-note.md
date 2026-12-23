## Overview

5.7.0 adds one option to the Helm chart: the TURN authentication (zrest) secrets can come from an existing Kubernetes `Secret` instead of the Helm values. The coturn server and the image recipe are the same as in 5.6.0. The image is rebuilt, so it picks up the Debian bookworm package updates available at build time. The structured release declaration is [`declaration.json`](declaration.json).

Existing values keep working unchanged. Deploy the image and the chart of the same release.

### Highlights

**zrest secrets from an existing Secret**: set `secrets.secretRef` to the name of a `Secret` in the release namespace and the chart mounts it instead of rendering its own `coturn` Secret from `secrets.zrestSecrets`. The secrets can then be managed outside Helm, for example by Terraform or a secrets operator, without being written into the coturn values.

## Breaking changes

None.

## Configuration

- New chart value `secrets.secretRef` (default unset): name of an existing `Secret` in the release namespace that holds the zrest secrets, one per line. When it is set, the chart renders no `Secret`, and `secrets.zrestSecrets` must be left unset: setting both fails the install.
- New chart value `secrets.secretKey` (default `zrest_secret.txt`): the key of that `Secret` holding the secrets. Only used with `secrets.secretRef`.
- coturn reads the secrets only at startup. With `secrets.secretRef`, the pods do not restart when that `Secret` changes: restart them yourself, for example with a reloader annotation in `podAnnotations`.

---

## Details

- Existing Secret for the zrest secrets: [#83](https://github.com/wireapp/coturn/pull/83), [`17460466`](https://github.com/wireapp/coturn/commit/17460466)
