# nwaku-railgun

Standalone Helm chart for deploying `nwaku` with configurable persistence, secret management, private or public network exposure, and websocket ingress.

## Chart Location

The chart lives at `charts/nwaku-railgun`.

Example values files live under `charts/nwaku-railgun/examples`.

## Design Notes

- Helm-native naming and namespaces are used by default.
- The chart is provider-agnostic for ingress TLS.
- TLS is configured using standard Kubernetes ingress fields.
- Provider-specific behavior such as `cert-manager` or Traefik is configured through ingress annotations.
- Public address advertisement is explicit. The chart does not infer public multiaddrs from ingress settings.

## Install

```bash
helm upgrade --install nwaku ./charts/nwaku-railgun \
  --namespace waku \
  --create-namespace \
  -f values.yaml
```

Published chart installs use GHCR OCI:

```bash
helm install nwaku oci://ghcr.io/suicide/charts/nwaku-railgun \
  --version 0.1.0 \
  --namespace waku \
  --create-namespace \
  -f values.yaml
```

The chart fails fast unless you configure one secret strategy:

- `secrets.existingSecret=<name>`
- `secrets.create=true`

## Minimum Working Install

Use an existing secret for a private in-cluster Railgun node:

```yaml
secrets:
  existingSecret: nwaku-secrets
```

Or create the secret in-chart:

```yaml
secrets:
  create: true
  data:
    nodekey: "your-node-key"
```

## Core Configuration

### Secrets

Use an existing secret:

```yaml
secrets:
  create: false
  existingSecret: nwaku-secrets
```

Create the secret from chart values:

```yaml
secrets:
  create: true
  data:
    nodekey: "your-node-key"
```

When `config.rlnRelay.enabled=true`, the secret must also include:

- `rlnRelayCredPassword`
- `keystore`

### Persistence

Create a PVC:

```yaml
persistence:
  enabled: true
  size: 10Gi
```

Use an existing PVC:

```yaml
persistence:
  enabled: true
  existingClaim: nwaku-data
```

Disable persistence for ephemeral storage:

```yaml
persistence:
  enabled: false
```

### QUIC Transport

QUIC is enabled by default. It listens on UDP using the same port number as the libp2p TCP port (`service.p2p.libp2p.port`, `30000` by default). Enable the p2p service to accept inbound QUIC connections; the service then exposes both TCP and UDP on that port. Disable QUIC with:

```yaml
config:
  quic:
    enabled: false
```

Outbound QUIC works even when the p2p service is disabled. When `config.network.advertise.extMultiaddrOnly=true`, the QUIC address is not announced automatically. Add it explicitly if peers should dial this node over QUIC:

```yaml
config:
  network:
    advertise:
      extMultiaddrs:
        - "/dns4/waku.example.com/tcp/30000/p2p/16Uiu2..."
        - "/dns4/waku.example.com/udp/30000/quic-v1/p2p/16Uiu2..."
```

## Examples

### Private In-Cluster Node

This is the default exposure model. The node stays private, can still connect out to external peers, and uses the Railgun peer defaults.

```yaml
secrets:
  existingSecret: nwaku-secrets
```

### Internal Peer Node

Use this mode when the node should only be reachable inside the cluster, but still expose p2p, websocket, and REST to in-cluster consumers. This is suitable for additional nodes that connect through your front-facing fleet without using public `NodePort` or ingress exposure.

```yaml
secrets:
  existingSecret: nwaku-secrets

service:
  rpc:
    enabled: true
    type: ClusterIP
  p2p:
    enabled: true
    type: ClusterIP
  websocket:
    enabled: true
    type: ClusterIP

ingress:
  websocket:
    enabled: false

config:
  relay: true
  store: false
  filter: false
  lightpush: false
  relayPeerExchange: false
  relayServiceRatio: "100:0"
  rendezvous: false
  websocketSupport: true
  rest:
    enabled: true
    address: 0.0.0.0
    admin: false
  network:
    dnsAddrsNameServers:
      - 10.96.0.10
    staticNodes:
      - "/dns4/waku2.privatepaymaster.com/tcp/30000/p2p/16Uiu2HA..."
      - "/dns4/relay-a.rootedinprivacy.com/tcp/8000/wss/p2p/16Uiu2HA..."
    dnsDiscoveryUrl: ""
    discv5Discovery: false
```

### Public Node

Public p2p exposure is opt-in. Enable the p2p service and, if needed, websocket ingress separately.

```yaml
secrets:
  existingSecret: nwaku-secrets

service:
  p2p:
    enabled: true
    type: NodePort
```

For a publicly reachable node, service exposure and public address advertisement are separate concerns. Enabling `service.p2p` exposes ports, but it does not automatically publish usable external multiaddrs. Configure `config.network.advertise.enabled=true` and set explicit `config.network.advertise.extMultiaddrs` when you want peers to discover the node via your public address.

Example:

```yaml
service:
  p2p:
    enabled: true
    type: NodePort

config:
  network:
    advertise:
      enabled: true
      extMultiaddrOnly: true
      extMultiaddrs:
        - "/dns4/waku.example.com/tcp/30000/p2p/16Uiu2..."
        - "/dns4/waku.example.com/udp/30000/quic-v1/p2p/16Uiu2..."
        - "/dns4/waku.example.com/tcp/443/wss/p2p/16Uiu2..."
```

### Public Websocket Ingress With cert-manager

```yaml
secrets:
  existingSecret: nwaku-secrets

service:
  p2p:
    enabled: true
    type: NodePort
  websocket:
    enabled: true

ingress:
  websocket:
    enabled: true
    className: nginx
    host: waku.example.com
    annotations:
      cert-manager.io/cluster-issuer: letsencrypt-prod
    tls:
      enabled: true
      secretName: waku-websocket-tls
```

### Public Websocket Ingress With Traefik

```yaml
secrets:
  existingSecret: nwaku-secrets

service:
  p2p:
    enabled: true
    type: NodePort
  websocket:
    enabled: true

ingress:
  websocket:
    enabled: true
    className: traefik
    host: waku.example.com
    annotations:
      traefik.ingress.kubernetes.io/router.entrypoints: websecure
      traefik.ingress.kubernetes.io/router.tls: "true"
      traefik.ingress.kubernetes.io/router.tls.certresolver: le-http
    tls:
      enabled: true
      secretName: waku-websocket-tls
```

### Existing TLS Secret Without Provider-Specific Automation

```yaml
secrets:
  existingSecret: nwaku-secrets

service:
  websocket:
    enabled: true

ingress:
  websocket:
    enabled: true
    host: waku.example.com
    tls:
      enabled: true
      secretName: waku-websocket-tls
```

## Exposure Model

- `service.rpc` is intended to stay internal by default.
- `service.p2p` controls public or private libp2p/discv5 exposure.
- `service.websocket` exposes the websocket backend service.
- `ingress.websocket` adds external websocket routing and optional TLS termination.

Default private exposure uses:

- `service.p2p.enabled=false`
- `service.websocket.enabled=false`
- `ingress.websocket.enabled=false`

Internal-only service exposure uses:

- `service.rpc.type=ClusterIP`
- `service.p2p.type=ClusterIP`
- `service.websocket.type=ClusterIP`
- `ingress.websocket.enabled=false`

Public exposure uses:

- `service.p2p.type=NodePort`
- `service.p2p.enabled=true`

## Additional Peers

The default peer list is Railgun-specific. You can also append peers from an independently hosted fleet:

```yaml
config:
  network:
    additionalStaticNodes:
      - "/dns4/waku1.privatepaymaster.com/tcp/30000/p2p/16Uiu2HAkypTi3rsec2pkht6vUGTQHr2fkMjsACwM5hpEqEnrcyvE"
      - "/dns4/waku2.privatepaymaster.com/tcp/30000/p2p/16Uiu2HAmSbCr93dtYB3hAckmXKd3B5Qo7S9YoSri3exjLhGYBWfd"
```

## DNS-Based Multiaddrs

`nwaku` resolves `/dns4`, `/dns6`, and `/dnsaddr` peers using its own resolver settings. If `config.network.dnsAddrsNameServers` is unset, v0.40.0 and later use the pod resolver (`/etc/resolv.conf`). In Kubernetes that is cluster DNS, so cluster-local names such as `*.svc.cluster.local` resolve without extra configuration. Set `config.network.dnsAddrsNameServers` only to bypass cluster DNS.

Pin resolvers explicitly:

```yaml
config:
  network:
    dnsAddrsNameServers:
      - 10.96.0.10
      - 1.1.1.1
```

This renders to:

```toml
dns-addrs-name-server=["10.96.0.10", "1.1.1.1"]
```

## Upgrading to nwaku v0.41.1

The default image is `quay.io/wakuorg/nwaku-pr:v0.41.1`. Docker Hub does not publish this tag. The container entrypoint is `/usr/bin/logosdeliverynode`, which this chart already invokes through the image entrypoint.

Rendered config is unchanged from v0.41.0. The v0.41.0 notes still apply.

## Upgrading to nwaku v0.41.0

Rendered config is unchanged from v0.40.0. The notes below still apply.

- Filter pushes reuse one stream per subscriber. On v0.40.0, filter over QUIC stopped after about 100 messages.
- Store-sync, off unless set, now syncs only with peers that advertise the same shard set.
- `--log-output` is new and optional. Unset keeps stdout, which is what this chart uses.
- `--max-pure-libp2p-peers` is accepted and ignored, and removed in v0.42.0. This chart does not render it.

## Upgrading to nwaku v0.40.0

- Peer multiaddrs render as `entry-node`. `staticnode` is deprecated and removed in v0.42.0. `config.network.staticNodes` and `additionalStaticNodes` are unchanged.
- `relay-peer-exchange` and `rln-relay-dynamic` are omitted unless set to `true`. Both are obsolete. On-chain RLN is the only mode. Setting either to `true` still renders the key, and nwaku warns.
- With autosharding, `config.network.shards` limits the relay mesh. The default `shards: [1]` joins `/waku/2/rs/5/1` only. On v0.39.2 that setting joined shards 0–5. List `[0, 1, 2, 3, 4, 5]` to restore that mesh. The schema requires at least one shard.
- Store-sync uses the WAKU-SYNC wire format. A v0.40.0 node cannot store-sync with v0.39 peers. Local SQLite queries are unaffected.
- These rendered keys still apply and warn, and are removed in v0.42.0: `filter-subscription-timeout`, `filter-max-peers-to-serve`, `peer-store-capacity`, and `ext-multiaddr-only`. There is no replacement for `ext-multiaddr-only`.

## Development

Lint the chart:

```bash
helm lint ./charts/nwaku-railgun
```

Render the chart:

```bash
helm template nwaku ./charts/nwaku-railgun
```

Render the chart with a valid example file:

```bash
helm template nwaku ./charts/nwaku-railgun \
  -f ./charts/nwaku-railgun/examples/private.yaml
```

The chart fails fast unless you set one secret strategy, so plain `helm template` requires either an example file or an override such as `--set secrets.existingSecret=nwaku-secrets`.

## CI

GitHub Actions validates the chart on every pull request and on pushes to `master` by running:

- `helm lint ./charts/nwaku-railgun`
- `helm template` with each example values file under `charts/nwaku-railgun/examples`

## Publishing

Chart releases are published to `oci://ghcr.io/suicide/charts/nwaku-railgun`.

Pull a published chart:

```bash
helm pull oci://ghcr.io/suicide/charts/nwaku-railgun --version 0.1.0
```

Install a published chart:

```bash
helm install nwaku oci://ghcr.io/suicide/charts/nwaku-railgun \
  --version 0.1.0 \
  --namespace waku \
  --create-namespace \
  -f values.yaml
```

Release flow:

1. Bump `version` in `charts/nwaku-railgun/Chart.yaml`.
2. Merge the version change to `master`.
3. Create and push a matching tag such as `v0.1.1`.
4. GitHub Actions packages the chart and pushes it to GHCR.

The release workflow rejects tags that do not match the chart version.

## License

This project is licensed under the MIT License. See `LICENSE`.
