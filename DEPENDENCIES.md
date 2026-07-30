# Cross-organization dependency register

This register covers first-party repository dependencies used by
`digitaltwin-run`. Generic third-party packages, container images and operating
system packages are intentionally outside its scope.

The dependency classes are:

- **required** — needed by a documented runnable scenario;
- **optional** — enables an additional integration or build path;
- **reference** — defines a contract or verification source but is not loaded
  directly at runtime;
- **development** — used to analyze, validate or maintain a twin repository.

## Runtime and product dependencies

| Repository | Status | Delivery | Description | Consumers |
| --- | --- | --- | --- | --- |
| [`uri-twin/uri-twin-core`](https://github.com/uri-twin/uri-twin-core) | required | pinned npm Git dependency (`v0.2.3`) | Reviewed baselines, safe observation envelopes, capability maps and named-intent resolution. | `linkedin-service-twin`, `youtube-service-twin` |
| [`if-uri/urirun`](https://github.com/if-uri/urirun) | required | wheel, installer | Language-neutral URI runtime, CLI, mesh and handler dispatch. | `pc1`, `pc2`, `pc-user-pl`, `urirun-twin-human` |
| [`if-uri/urirun-contract`](https://github.com/if-uri/urirun-contract) | required | vendored wheel | Declarative route contracts, gates, code generation and drift checks. | `pc1` |
| [`if-uri/urirun-flow`](https://github.com/if-uri/urirun-flow) | required | vendored wheel | Typed URI flow authoring with Pydantic and YAML conversion. | `pc1` |
| [`if-uri/urirun-work`](https://github.com/if-uri/urirun-work) | optional | pinned source archive | Shared scheduler and hierarchical `repo/path` lock contract used by the work connector. | `urirun-twin-human` (through `urirun-connector-work`) |
| [`if-uri/urirun-capability`](https://github.com/if-uri/urirun-capability) | reference | contract descriptors | Minimal invariant capability model used by scenarios to select actions. | `pc-user-pl` |
| [`if-uri/ifuri-com`](https://github.com/if-uri/ifuri-com) | required | Compose bind mount | ifURI website and PHP business surface served inside the virtual network. | `ifuri-customer`, `ifuri-buyer` |
| [`if-uri/get-ifuri-com`](https://github.com/if-uri/get-ifuri-com) | required | Compose bind mount, HTTP installer | Static installer and wheelhouse from which `pc2` installs urirun. | `ifuri-customer`, `pc2` |
| [`if-uri/urirun-multiplatform-test`](https://github.com/if-uri/urirun-multiplatform-test) | optional | image/build reference | Independent Linux, Windows and macOS installation and CLI verification. | `pc-user-pl`, `pc1` |

## Connector dependencies

| Repository | Status | Delivery | Description | Consumers |
| --- | --- | --- | --- | --- |
| [`urirun-connectors/urirun-connector-linkedin`](https://github.com/urirun-connectors/urirun-connector-linkedin) | required | reviewed URI contract | Official LinkedIn REST API routes and credential-free local post drafting. Publication remains externally gated. | `linkedin-service-twin` |
| [`urirun-connectors/urirun-connector-youtube`](https://github.com/urirun-connectors/urirun-connector-youtube) | required | reviewed URI contract | Public video metadata, transcript and highlight queries. The current connector intentionally has no upload route. | `youtube-service-twin` |
| [`urirun-connectors/urirun-connector-human`](https://github.com/urirun-connectors/urirun-connector-human) | required | source mount | First-class human tasks, approvals and physical-world actions through `human://`. | `pc1` |
| [`urirun-connectors/urirun-connector-kvm`](https://github.com/urirun-connectors/urirun-connector-kvm) | required | vendored wheel, optional extra | Screen capture plus keyboard and mouse input through `kvm://`. | `pc1`, `pc-user-pl`, `urirun-twin-human` |
| [`urirun-connectors/urirun-connector-router`](https://github.com/urirun-connectors/urirun-connector-router) | required | vendored wheel | Diagnoses and selects where each URI action executes. | `pc1` |
| [`urirun-connectors/urirun-connector-grants`](https://github.com/urirun-connectors/urirun-connector-grants) | optional | Python extra, host environment | Policy, grant and unlock control plane for bounded autonomy. | `urirun-twin-human` |
| [`urirun-connectors/urirun-connector-planfile`](https://github.com/urirun-connectors/urirun-connector-planfile) | optional | Python extra, host environment | Planfile task operations exposed as URI processes. | `urirun-twin-human` |
| [`urirun-connectors/urirun-connector-work`](https://github.com/urirun-connectors/urirun-connector-work) | optional | runtime integration | Lease-aware work control plane and guarded human/KVM handoff; consumes the lock contract from `if-uri/urirun-work`. | `urirun-twin-human` |
| [`urirun-connectors/urirun-connector-loop`](https://github.com/urirun-connectors/urirun-connector-loop) | optional | runtime integration | Corrective loop that delegates eligible KVM work to a human twin. | `urirun-twin-human` |
| [`urirun-connectors/urirun-connector-twin`](https://github.com/urirun-connectors/urirun-connector-twin) | optional | runtime integration | Environment probing, imperative twin plans and Docker mock fallback. | `urirun-twin-human` |
| [`urirun-connectors/urirun-connector-human-twin`](https://github.com/urirun-connectors/urirun-connector-human-twin) | optional | runtime integration | Scoped delegated representation using `delegation://` and `approval://`. | `urirun-twin-human` |

## Development and analysis dependencies

The migrated twin repositories share generated `project.sh` maintenance
scripts. These tools do not belong in runtime containers unless a scenario
explicitly invokes them.

| Repository | Description | Used for |
| --- | --- | --- |
| [`semcod/regix`](https://github.com/semcod/regix) | Measures code-quality regressions between Git versions. | maintenance scripts |
| [`semcod/prefact`](https://github.com/semcod/prefact) | Python quality analysis with LLM-aware rules. | static quality scan |
| [`semcod/vallm`](https://github.com/semcod/vallm) | Validation toolkit for generated or modified code. | optional validation |
| [`semcod/redup`](https://github.com/semcod/redup) | Polyglot structural, fuzzy and intent-aware duplication analysis. | duplication reports |
| [`semcod/code2logic`](https://github.com/semcod/code2logic) | Control/data-flow and call-graph analysis. | analysis pipeline |
| [`semcod/code2llm`](https://github.com/semcod/code2llm) | Generates TOON architecture, health and refactoring reports. | `project/*` reports |
| [`semcod/goal`](https://github.com/semcod/goal) | Commit and release workflow automation. | optional repository maintenance |
| [`semcod/planfile`](https://github.com/semcod/planfile) | Work-item and SDLC automation platform. | `pc2` task commands and connector backing |
| [`semcod/sumd`](https://github.com/semcod/sumd) | Structured project documentation and summaries. | `SUMD.md` and `SUMR.md` generation |
| [`oqlos/doql`](https://github.com/oqlos/doql) | Declarative project and topology description language. | `app.doql.less` adoption |
| [`tom-sapletta-com/glon`](https://github.com/tom-sapletta-com/glon) | Garbage-collection and memory-management utilities. | maintenance scripts |

## Required sibling workspace layout

Current Compose files use local bind mounts, so a complete development checkout
uses sibling organization directories:

```text
~/github/
├── digitaltwin-run/
│   ├── ifuri-customer/
│   ├── net-user-pl/
│   ├── pc1/
│   └── ...
├── if-uri/
│   ├── ifuri-com/
│   ├── get-ifuri-com/
│   └── urirun/
└── urirun-connectors/
    └── urirun-connector-human/
```

Known path debt: `ifuri-customer/compose.ifuri.yml` still contains the historic
paths `../ifuri-com` and `../get-ifuri-com`. After the organization move, their
canonical locations are `../../if-uri/ifuri-com` and
`../../if-uri/get-ifuri-com`. A future Compose change should replace these
assumptions with explicit environment variables or separately checked-out build
contexts.

## Subactor boundary

No current twin declares a direct dependency on `subactor/*`. In particular,
[`subactor/github-com`](https://github.com/subactor/github-com) simulates GitHub
for agent orchestration and remains outside the executable twin runtime. If a
reusable GitHub digital twin is extracted later, it should receive its own
repository and an explicit entry in this register.
