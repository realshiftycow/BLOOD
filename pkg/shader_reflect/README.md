# shader_reflect

Pure-Blood shader layout reflection, slot mapping, module validation and variant caching for
headless compute and offscreen raster pipelines. Depends only on `gpu`; no capabilities, FFI,
native bindings or unchecked-memory constructs.

## layout.blood

- Stage masks: `STAGE_VERTEX_BIT`, `STAGE_FRAGMENT_BIT`, `STAGE_COMPUTE_BIT`,
  `STAGE_ALL_BIT` and `StageMask` with `empty/vertex/fragment/compute/all`, `union`,
  `intersect`, `contains`, `is_empty`, `stage_count` and `is_single`.
- `BindingKind` covers uniform, read-only/read-write/atomic storage buffers, 1D/2D/3D/2D-array/cube
  sampled textures, 2D/2D-array depth textures, 2D/3D/2D-array storage textures, samplers and
  comparison samplers, with stable numeric codes and buffer/texture/sampler/access predicates.
  `texture_format_code` assigns a stable code to every `gpu.TextureFormat` variant.
- `StructDesc.build` computes exact std140/std430 offsets, alignment, array stride and trailing
  padding from `FieldDesc` lists, rejecting empty struct/field names, empty structs, duplicate
  fields, zero-length arrays and overflow. `StructDesc.verify` validates manual layouts against
  the selected rule, including alignment, stride, size, ascending non-overlapping fields and unique
  non-empty struct and field names. Uses `gpu.is_pow2_u64` and `gpu.align_up_u64`.
- `BindingEntry` describes one binding: group, binding, name, `BindingKind`, `StageMask`,
  `min_binding_size`, `struct_stride`, optional `gpu.TextureFormat`, read/write flags, dynamic
  offset and array count. `build_bind_group_layout`, `build_pipeline_layout` and
  `pipeline_layout_from_entries` validate and canonically sort entries/groups, enforce
  `LayoutLimits` (groups, per-group bindings, storage/uniform buffers, dynamic offsets, textures,
  samplers, push constants) and reject inconsistent flags, invalid stage bits, dynamic-offset
  arrays, non-storage-capable or depth storage-texture formats, formats on non-textures and
  writable bindings in vertex stages unless `LayoutOptions.allow_writable_in_vertex` is set.
  Fingerprints are `gpu.CacheKey` values from `gpu.CacheKey.hash_bytes` over a canonical
  `std.bytes.Bytes` encoding, so they are insertion-order independent.
- `merge_stage_layouts` and `merge_stage_layouts_with_push` merge vertex and fragment entries,
  unioning stages and rejecting conflicts in kind, format, stride, binding size, dynamic offset,
  access, array count or name. `merge_compute_layout` builds a compute-only pipeline layout,
  accepting empty or compute-only stages, rejecting vertex/fragment or unknown stage bits and
  taking optional push-constant bytes (`0` for none).
- `check_bind_group_compatible` validates runtime `ActualBinding` lists against a
  `BindGroupLayout`: kind, minimum size, offset/range, offset and array-stride alignment,
  array span with checked arithmetic, optional format match, and missing, extra or duplicate
  bindings.

## mapping, module and cache

- `mapping.blood`: deterministic Vulkan, Metal and WebGPU slots from a canonical
  `PipelineLayout`, with lookups and structural mapping verification.
- `module.blood`: SPIR-V, MSL source and metallib validation, plus module metadata and digests.
- `cache.blood`: canonical variant keys and a bounded, versioned shader-variant cache.

## Binding manifests

`BindingManifest.build` accepts a vector of `ManifestBinding` values. Each names a resource,
its `BindingKind`, logical `(group, binding)`, visible `stages` and optional native `metal_slot`.
`from_json` validates the same data; `to_json` includes resolved slots. Groups are 0–3 and
binding numbers 0–999 (the portable WebGPU range). Buffer, texture and sampler indices are
independent, with 31, 128 and 16 slots respectively. Explicit slots take priority. Missing
slots use the lowest free index for all visible stages, in sorted `(group, binding)` order.
A single binding can be visible to both vertex and fragment stages. Distinct bindings may
reuse a native index only in disjoint stages or different argument tables.

For typed bundles construct `BindingManifest { bindings, workgroup_size, shared_bytes,
uses_subgroups, precise }` and call `.resolve()` to validate and sort. `WorkgroupSize` has
`x`, `y`, `z` fields. `ManifestBinding` carries optional `gpu.StorageAccess`, a byte `stride`
for buffers, and an optional `gpu.TextureFormat` for storage textures. `dimension()` returns
the shape encoded by `kind`. `shader_desc(format, label)` sets `fast_math` to `!precise`.
The manifest and its nested records derive `std.Json`. `from_json` also calls `.resolve()`.

Use `fingerprint()` for a variant key's `layout_fingerprint` or combine it with an existing
layout digest using `gpu.CacheKey.hash_pair`.

`ShaderModule.binding_manifest()` reflects module-wide declarations with the selected stage.
WGSL supports literal decimal attributes and directly declared resource types. It does not
evaluate constants or resolve aliases. SPIR-V uses `OpName` when present, otherwise a stable
coordinate name. Descriptor arrays, combined image samplers and unrepresented image shapes
fail with `UnsupportedBinding`. SPIR-V sampler declarations do not encode comparison mode;
use an explicit manifest for comparison samplers and frontend-assigned Metal indices.
Supply shared memory usage, subgroup use and buffer strides from the frontend where known.
SPIR-V `NoContraction` sets `precise`; WGSL uses the workgroup size supplied to `from_wgsl`.
