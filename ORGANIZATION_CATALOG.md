# Organization catalog

This catalog defines repository ownership boundaries for the Digital Twin Run ecosystem. The complete account-level organization inventory is stored in [`organizations.txt`](organizations.txt), and the current site-only organization review is in [`ORGANIZATION_AUDIT.md`](ORGANIZATION_AUDIT.md).

## Canonical ownership

| Organization | Status | Canonical responsibility | Main dependencies |
| --- | --- | --- | --- |
| `digitaltwin-run` | active | Executable twins, simulated environments, actor journeys, evidence and twin-authoring tools | `if-uri`, `urirun-connectors`, `semcod`, `oqlos` |
| `uri-twin` | active | Versioned service capability baselines, safe observations and deterministic intent resolution | `urirun-connectors`, `digitaltwin-run` |
| `if-uri` | active | URI runtime, protocols, contracts, execution primitives and product surfaces | `urirun-connectors` |
| `urirun-connectors` | active | Reusable protocol and system integrations consumed through URI routes | `if-uri` |
| `subactor` | active | Agent orchestration, delegation and actor runtimes; not the digital-twin runtime | connectors and external services |
| `semcod` | active | Code analysis, validation, duplication detection and maintenance tooling | repositories across the ecosystem |
| `oqlos` | active | Declarative project, topology and query languages | ecosystem development workflows |

## Related products kept separate

| Organization | Decision | Reason |
| --- | --- | --- |
| `twinizer` | keep | Generates and analyzes twins; it is a tool product rather than a twin instance. The obsolete `digitaltwin` prototype is archived. |
| `safetytwin` | keep | Independent real-time safety/VM twin platform with its own sharing product. Integrate through documented dependencies instead of repository transfer. |
| `veridock` | keep, consolidate internally | Document-verification and SVG/PWA product. Generic converters may become shared packages, but product repositories do not belong to Digital Twin Run. |
| `biotlab` | review | Hardware/healthcare research identity. Move only executable device simulations, not upstream hardware projects or forks. |
| `cybernetyka` | review for archival | Old language examples and models; no direct Digital Twin Run ownership established. |
| `pydock-com` | keep or archive as a product unit | Product and identity repositories, not Dock2Tauri implementation ownership. |
| `uripoint` | keep, review activity | URI endpoint/video product scope distinct from the `if-uri` runtime. |
| `tom-sapletta-com` | incubation only | Personal prototypes should move to a canonical organization when maintained; confirmed duplicates should be archived. |

## Repository placement rules

1. Put runnable twin instances and their evidence in `digitaltwin-run`.
2. Put reusable URI execution primitives in `if-uri`.
3. Put integrations with protocols, applications and devices in `urirun-connectors`.
4. Put reviewed capability maps and deterministic resolution primitives in `uri-twin`.
5. Put agent delegation and orchestration in `subactor`.
6. Keep branded products in their own organization and declare cross-organization dependencies.
7. Do not create an organization for a single experimental repository; incubate it in the personal account or the closest canonical organization.
8. Rename `scratch`, `test`, `python` and similarly generic repositories before treating them as canonical.
9. Archive superseded repositories only after preserving history or documenting the successor.

## Current consolidation record

| Previous repository | Current state | Canonical successor |
| --- | --- | --- |
| `tom-sapletta-com/urirun-llm-runtime` | archived duplicate | `if-uri/urirun-llm-runtime` |
| `twinizer/digitaltwin` | archived obsolete prototype | `twinizer/python` for generation tooling; `digitaltwin-run/*` for runnable twins |
| `digitaltwin-run/taurido` | history merged, archived | `digitaltwin-run/dock2tauri` |
| `digitaltwin-run/tauridock` | archived prototype | `digitaltwin-run/dock2tauri` |
| `digitaltwin-run/python` | renamed | `digitaltwin-run/twin-vm-converter` |
| `digitaltwin-run/scratch` | renamed | `digitaltwin-run/rpi-blockly-iot` |
| `digitaltwin-run/scratch1` | renamed | `digitaltwin-run/blockly-infra-editor` |
