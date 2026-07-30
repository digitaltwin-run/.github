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
- [`linkedin-service-twin`](https://github.com/digitaltwin-run/linkedin-service-twin)
  and [`youtube-service-twin`](https://github.com/digitaltwin-run/youtube-service-twin)
  model external social-service capabilities, local launch drafts and explicit
  gaps before any account creation or publication.

Design, authoring and packaging tools live here as well, including `designer`,
`interactions`, `modules`, `pwa`, `dockemu`, `dock2tauri`,
`twin-vm-converter`, `blockly-infra-editor` and `rpi-blockly-iot`.
The former `taurido` and `tauridock` repositories are archived; their canonical
successor is `dock2tauri`.

## Ecosystem boundaries

- Runtime and protocol implementations belong to
  [`if-uri`](https://github.com/if-uri).
- Reusable integrations belong to
  [`urirun-connectors`](https://github.com/urirun-connectors).
- Agent orchestration belongs to
  [`subactor`](https://github.com/subactor).
- Executable environments, actors and evidence belong here.
- Runnable external-service twins belong here; reusable service connectors stay
  in `urirun-connectors`, and the map/resolution contract stays in `uri-twin`.

## Cross-organization dependencies

Digital twins intentionally consume reusable runtime and connector repositories
instead of copying their implementations.

### Runtime, contracts and product surfaces

| Repository | Responsibility | Main consumers |
| --- | --- | --- |
| [`uri-twin/uri-twin-core`](https://github.com/uri-twin/uri-twin-core) | Reviewed capability maps and fail-closed named-intent resolution | `linkedin-service-twin`, `youtube-service-twin` |
| [`if-uri/urirun`](https://github.com/if-uri/urirun) | URI runtime, CLI, mesh and handler dispatch | `pc1`, `pc2`, `pc-user-pl`, `urirun-twin-human` |
| [`if-uri/urirun-contract`](https://github.com/if-uri/urirun-contract) | Declarative route contracts, validation and code generation | `pc1` vendored runtime |
| [`if-uri/urirun-flow`](https://github.com/if-uri/urirun-flow) | Typed URI flow authoring and YAML conversion | `pc1` vendored runtime |
| [`if-uri/urirun-work`](https://github.com/if-uri/urirun-work) | Shared scheduler and hierarchical resource-lock contract | `urirun-twin-human`, through `urirun-connector-work` |
| [`if-uri/urirun-capability`](https://github.com/if-uri/urirun-capability) | Minimal capability descriptors used to reason about available actions | `pc-user-pl` scenarios |
| [`if-uri/ifuri-com`](https://github.com/if-uri/ifuri-com) | Product website and PHP business surface mounted into the twin | `ifuri-customer`, indirectly `ifuri-buyer` |
| [`if-uri/get-ifuri-com`](https://github.com/if-uri/get-ifuri-com) | Static installer and wheelhouse served inside the virtual internet | `ifuri-customer`, `pc2` |
| [`if-uri/urirun-multiplatform-test`](https://github.com/if-uri/urirun-multiplatform-test) | Cross-platform installation and CLI verification; optional desktop-image provenance | `pc-user-pl`, `pc1` |

### Reusable connectors

| Repository | URI responsibility | Main consumers |
| --- | --- | --- |
| [`urirun-connector-linkedin`](https://github.com/urirun-connectors/urirun-connector-linkedin) | Official LinkedIn API and local credential-free post drafting through `linkedin://` | `linkedin-service-twin` |
| [`urirun-connector-youtube`](https://github.com/urirun-connectors/urirun-connector-youtube) | Public metadata, transcript and highlight queries through `youtube://`; no upload route | `youtube-service-twin` |
| [`urirun-connector-human`](https://github.com/urirun-connectors/urirun-connector-human) | Human tasks, approvals and physical-world actions through `human://` | `pc1` scenario |
| [`urirun-connector-kvm`](https://github.com/urirun-connectors/urirun-connector-kvm) | Screen capture and keyboard/mouse input through `kvm://` | `pc1`, `pc-user-pl`, `urirun-twin-human` |
| [`urirun-connector-router`](https://github.com/urirun-connectors/urirun-connector-router) | Selects and diagnoses where a URI action executes | `pc1` runtime |
| [`urirun-connector-grants`](https://github.com/urirun-connectors/urirun-connector-grants) | Policy, grants and explicit autonomy unlocks | `urirun-twin-human` |
| [`urirun-connector-planfile`](https://github.com/urirun-connectors/urirun-connector-planfile) | Exposes Planfile work items as URI processes | `urirun-twin-human` |
| [`urirun-connector-work`](https://github.com/urirun-connectors/urirun-connector-work) | Lease-aware autonomous work control plane backed by `if-uri/urirun-work` lock semantics | `urirun-twin-human` integration |
| [`urirun-connector-loop`](https://github.com/urirun-connectors/urirun-connector-loop) | Corrective autonomy loop and twin delegation | `urirun-twin-human` integration |
| [`urirun-connector-twin`](https://github.com/urirun-connectors/urirun-connector-twin) | Environment probes, twin plans and Docker fallback | `urirun-twin-human` integration |
| [`urirun-connector-human-twin`](https://github.com/urirun-connectors/urirun-connector-human-twin) | Scoped delegated representation of a human decision maker | `urirun-twin-human` integration |

There is currently no direct runtime dependency on a `subactor/*` repository.
`subactor/github-com` remains an agent-orchestration simulator, not a twin
runtime component.

The complete dependency register—including development and analysis tooling,
delivery mode, status and workspace layout—is in
[`DEPENDENCIES.md`](https://github.com/digitaltwin-run/.github/blob/main/DEPENDENCIES.md).
The machine-readable organization and dependency map is maintained in
[`twin-manifest.yaml`](https://github.com/digitaltwin-run/.github/blob/main/twin-manifest.yaml).
The broader ownership and organization registry is maintained in
[`ORGANIZATION_CATALOG.md`](https://github.com/digitaltwin-run/.github/blob/main/ORGANIZATION_CATALOG.md).
