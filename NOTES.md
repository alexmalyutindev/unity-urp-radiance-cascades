# Improvement notes

These are code-review findings and follow-up ideas, not claims that the current implementation has been validated across all devices or render configurations. For the active pass sequence and non-integrated experiments, see the [implementation overview](./docs/implementation.md).

## Completed

- **Depth-aware SH upsampling.** Final SH interpolation now weights each of its four bilinear probe samples by compatibility with the current pixel's linear depth and that probe's min/max depth interval. The fixed tolerance and the possibility of overlapping intervals are documented in the [implementation overview](./docs/implementation.md).
- **Diffuse SH construction.** `CombineSH` now cosine-filters its 16 directional radiance bins, fits five world-axis irradiance samples to L0/L1, and uses an orthonormal probe frame with sector directions ordered to match the bitmask bins.

## Highest priority

1. **Restore terminal-cascade environment lighting.** [`RadianceCascades.compute`](./Packages/com.alexmalyutindev.radiance-cascades-urp/Core/Shaders/RadianceCascades.compute) `GetEnvironmentLighting` returns black before the `SampleSH9` call, so the existing ambient SH data is never evaluated there. Decide whether the terminal source should be the ambient probe, an environment cubemap, or both, and remove the unconditional black result.
2. **Correct and validate min/max depth downsampling on every graphics API.** [`MinMaxDepthPass`](./Packages/com.alexmalyutindev.radiance-cascades-urp/Core/MinMaxDepth/MinMaxDepthPass.cs) already notes that its non-Metal/non-Vulkan intermediate path produces incorrect min/max values. Compare every mip against a CPU/reference reduction on supported backends before relying on its tracing results.
3. **Make the deferred-renderer requirement explicit and safe.** [`RadianceCascadesPass`](./Packages/com.alexmalyutindev.radiance-cascades-urp/Core/Passes/RadianceCascadesPass.cs) reads G-buffer attachments directly. Either fail clearly when the expected deferred resources are unavailable or implement a separate forward-compatible composition path (including a deliberate normal source).

## Compatibility and robustness

4. **Align Unity/URP support declarations.** [`package.json`](./Packages/com.alexmalyutindev.radiance-cascades-urp/package.json) declares Unity 2022.3 and URP 14.0.10, while [`Packages/manifest.json`](./Packages/manifest.json) resolves URP 17.3.0. Choose and test the supported baseline, then update the package metadata and setup instructions consistently.
5. **Unify render-target sizing.** The helper passes derive sizes from the camera target descriptor while cascade work uses scaled dimensions and separate padding formulas. Base all related resources on a shared descriptor, handle odd dimensions explicitly, and test dynamic resolution / render scale / camera stacking.
6. **Test G-buffer normal variants and graphics API behavior.** The composition shader assumes decoded world-space normals; its own note warns that URP's Accurate G-buffer Normals option uses octahedral encoding. Add a decode path or clearly reject that setting, and verify format, mip, and orientation assumptions on target APIs.

## Quality and maintainability

7. **Decide the fate of disconnected passes.** [`SmoothedDepthPass`](./Packages/com.alexmalyutindev.radiance-cascades-urp/Core/SmoothedDepth/SmoothedDepthPass.cs) is constructed but never enqueued, and the Hi-Z and voxelization paths are not connected to the active renderer feature. Either integrate and validate an intended path or remove/defer unused runtime wiring so the supported feature set is clear.
8. **Add repeatable visual and performance checks.** Capture reference outputs for small scenes (including depth discontinuities, emissive objects, camera edges, and changing resolution), then profile the pass costs and atlas sizes. Use those checks when changing fixed cascade counts, thread-group assumptions, or tracing constants.
9. **Expose debug views for intermediate data.** Add a supported way to inspect min/max depth, depth moments, blurred color mips, cascade atlas regions, and SH coefficients instead of relying on commented test branches.

The older TODOs about depth-guided upsampling and forward-pass sampling remain open; the latter is covered by item 3 if forward-renderer support is still a goal.
