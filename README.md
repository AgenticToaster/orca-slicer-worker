# orca-slicer-worker (AGPL-3.0)

Public, **AGPL-3.0** OrcaSlicer-derived slicing worker for The Thing Machine. This is a
**hard license boundary**. It lives in its own repository, its own build pipeline, and
its own deployment. It is published as open source under AGPL-3.0.

> **Phase 0 status: skeleton.** Only the license, the boundary rules, and the generic
> slicer job contract live here. The actual OrcaSlicer-derived implementation is added
> in **Phase 4**, by contributors working only in this repository.

## The boundary (read before contributing anywhere)

This worker exists so the proprietary Thing Machine product can *call* a slicer without
creating a credible source-disclosure claim against proprietary code.

**Allowed here:** OrcaSlicer-derived source, headers, libraries, GUI/rendering code,
plugins, and any modifications - all published under AGPL-3.0.

**Forbidden here:** proprietary Thing Machine product logic, billing, safety policy,
private data handling, or anything that should remain closed.

**Forbidden in proprietary repos** (e.g. `tm-mcp-slicer`, `tm-api`, `tm-web`):
importing, linking, vendoring, embedding, subclassing, dynamically loading, or
code-generating from OrcaSlicer-derived code; copying OrcaSlicer internal structs or
implementation snippets; or importing its GUI/rendering components.

The proprietary side talks to this worker **only** through the generic
[Slicer Job Contract](JOB_CONTRACT.md): artifact references, an explicit operation
manifest, profile IDs, and normalized result artifacts. The worker must remain
replaceable by any other slicer implementation without changing proprietary logic.

## Separation checklist

- Separate repository, image, deployment, resource pool, and license-notice process.
- No proprietary code or secrets in this repo or its images.
- Communication only via the documented job contract (no shared memory, no internal
  object graphs, no private slicer state crossing the boundary).
- Any exception requires legal review + a written boundary-impact note.

## Build & run (Phase 4+)

The image is built and published from this repo independently and referenced by the
platform Compose stack as a prebuilt image
(`ghcr.io/agentic-toaster/orca-slicer-worker`). It is never built from the proprietary
Compose context.

## License

GNU Affero General Public License v3.0. See [LICENSE](LICENSE). Network use is
distribution under AGPL-3.0: the corresponding source for this service is published in
this repository.
