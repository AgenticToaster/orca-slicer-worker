# Generic Slicer Job Contract

The **only** interface between the proprietary platform and this AGPL worker. It is
deliberately generic so the worker is replaceable by any slicer. The proprietary
`tm-mcp-slicer` facade owns business rules, authorization, and ThingBit/safety
preconditions; this worker only slices.

No OrcaSlicer-internal structures cross this boundary - only artifact references,
profile IDs, an explicit operation manifest, and normalized result artifacts.

## Submit a slice job (request)

```json
{
  "job_id": "job_...",
  "correlation_id": "corr_...",
  "operation": "slice",
  "input_artifact": {
    "uri": "s3://tm-artifacts/<key>.stl",
    "sha256": "<hex>",
    "format": "stl"
  },
  "printer_profile_id": "bambu_a1_0.4_pla",
  "parameters": {
    "layer_height_mm": 0.2,
    "infill_pct": 15,
    "supports": "auto"
  },
  "outputs": ["gcode", "estimates", "preview"],
  "limits": { "max_seconds": 300, "max_output_mb": 200 }
}
```

## Result (normalized)

```json
{
  "job_id": "job_...",
  "ok": true,
  "outputs": {
    "gcode": { "uri": "s3://tm-artifacts/<key>.gcode", "sha256": "<hex>" },
    "estimates": {
      "print_time_seconds": 5400,
      "filament_grams": 42.7,
      "filament_length_mm": 14230
    },
    "preview": { "uri": "s3://tm-artifacts/<key>.png", "sha256": "<hex>" }
  },
  "warnings": [],
  "slicer": { "name": "orca-slicer-worker", "version": "<semver>" }
}
```

## Failure (normalized)

```json
{
  "job_id": "job_...",
  "ok": false,
  "error_code": "SLICE_FAILED",
  "retryable": false,
  "developer_message": "non-manifold mesh at ..."
}
```

## Rules

- Inputs are referenced by signed artifact URI + checksum; the worker fetches/streams
  them, never receiving proprietary object graphs.
- Printer profiles are referenced by stable ID; the profile catalog is owned by the
  platform, not embedded as slicer internals across the boundary.
- The worker runs sandboxed with no arbitrary outbound network access.
- Versioning: the contract is versioned; changes are made backward-compatibly or with a
  new contract version negotiated by the facade.
