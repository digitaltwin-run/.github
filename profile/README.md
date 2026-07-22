# Digital Twin Run

Digital Twin Run hosts executable, reproducible simulations of people, devices,
networks and user journeys. A twin is expected to be runnable and observable,
not merely a static model.

## Reference environment

The main end-to-end environment is composed from small repositories with clear
responsibilities:

- [`net-user-pl`](https://github.com/digitaltwin-run/net-user-pl) provides the
  virtual internet, DNS, TLS, services, SMS and the URI event bus.
- [`pc-user-pl`](https://github.com/digitaltwin-run/pc-user-pl),
  [`mobile-user-pl`](https://github.com/digitaltwin-run/mobile-user-pl),
  [`pc1`](https://github.com/digitaltwin-run/pc1) and
  [`pc2`](https://github.com/digitaltwin-run/pc2) model user and operator
  devices.
- [`urirun-twin-human`](https://github.com/digitaltwin-run/urirun-twin-human),
  [`ifuri-buyer`](https://github.com/digitaltwin-run/ifuri-buyer) and
  [`ifuri-customer`](https://github.com/digitaltwin-run/ifuri-customer) model
  human actors and journeys.
- [`report`](https://github.com/digitaltwin-run/report) turns URI event streams
  into readable timelines and videos.

Design and packaging tools live here as well, including `designer`,
`interactions`, `modules`, `pwa`, `dockemu`, `dock2tauri`, `tauridock` and
`taurido`.

## Ecosystem boundaries

- Runtime and protocol implementations belong to
  [`if-uri`](https://github.com/if-uri).
- Reusable integrations belong to
  [`urirun-connectors`](https://github.com/urirun-connectors).
- Agent orchestration belongs to
  [`subactor`](https://github.com/subactor).
- Executable environments, actors and evidence belong here.

The machine-readable repository map is maintained in
[`twin-manifest.yaml`](https://github.com/digitaltwin-run/.github/blob/main/twin-manifest.yaml).

