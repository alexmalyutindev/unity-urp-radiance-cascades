# Implementation overview

This document describes the code currently connected to `RadianceCascadesFeature`, and separates it from supporting experiments that are not in that runtime path.

## Active renderer path

[`RadianceCascadesFeature`](../Packages/com.alexmalyutindev.radiance-cascades-urp/Core/RadianceCascadesFeature.cs) creates the depth, color, and cascade passes. It skips preview cameras and only enqueues the passes when the [`RadianceCascades` Volume component](../Packages/com.alexmalyutindev.radiance-cascades-urp/Core/RadianceCascades.cs) is active.

| Stage | Pass | Output and role |
|---|---|---|
| After deferred lights | [`MinMaxDepthPass`](../Packages/com.alexmalyutindev.radiance-cascades-urp/Core/MinMaxDepth/MinMaxDepthPass.cs) | Builds a linear-eye-depth min/max mip chain used to accelerate/guide tracing. |
| After deferred lights | [`VarianceDepthPass`](../Packages/com.alexmalyutindev.radiance-cascades-urp/Core/VarianceDepth/VarianceDepthPass.cs) | Stores linear depth and depth squared, generates mips, then blurs the moments. Tracing uses these moments to estimate depth spread. |
| After deferred lights | [`BlurredColorBufferPass`](../Packages/com.alexmalyutindev.radiance-cascades-urp/Core/BlurredColorBuffer/BlurredColorBufferPass.cs) | Downsamples scene color and builds a blurred mip chain for the coarser cascade samples. |
| After the skybox | [`RadianceCascadesPass`](../Packages/com.alexmalyutindev.radiance-cascades-urp/Core/Passes/RadianceCascadesPass.cs) | Runs the direction-first cascade compute and SH combination, then adds SH-evaluated diffuse lighting to the active camera color. |

The compute wrapper in [`RadianceCascades.compute.cs`](../Packages/com.alexmalyutindev.radiance-cascades-urp/Core/Shaders/RadianceCascades.compute.cs) uses `RadianceCascadesDirectionalFirstCS` from [`RadianceCascadeResources`](../Packages/com.alexmalyutindev.radiance-cascades-urp/Core/RadianceCascadeResources.cs). It dispatches five levels (0–4), from the highest level down to level 0. Each level traces two sub-rays, merges the next-level radiance except at the terminal level, and stores the result in regions of a 2D atlas. `CombineSH` cosine-weights the 16 directional bins into five diffuse irradiance samples, fits an L0/L1 function in world axes, and stores it in the four-tile SH atlas. Its cosine weights are normalized per sample to preserve constant radiance with the coarse 16-bin quadrature. The final raster pass interpolates those coefficients, evaluates them against the deferred G-buffer normal, multiplies by the G-buffer albedo, and additively blends the result.

The active data flow can be summarized as:

```text
camera depth ──┬──> min/max depth mip chain ───────────────────┐
               └──> blurred depth moments ────────────────────┤
camera color ──────> blurred color mip chain ─────────────────┤
                                                               v
                                                     cascade trace + merge
                                                               |
                                                               v
                                                        SH probe atlas
                                                               |
deferred normals + albedo ─────────────────────────────> SH evaluation
                                                               |
                                                               v
                                                   additive camera lighting
```

`RayScale` is the active volume control. The shader also relies on fixed cascade counts, ray/sector layouts, thread-group assumptions, and several fixed tracing constants; it is not currently a broad quality/performance configuration surface.

## Supporting code not in the active path

- [`SmoothedDepthPass`](../Packages/com.alexmalyutindev.radiance-cascades-urp/Core/SmoothedDepth/SmoothedDepthPass.cs) is constructed by the renderer feature, but it is not enqueued. The active radiance compute shader does not use its `_SmoothedDepth` texture.
- `HiZDepthPass` and its downsample shader are separate scaffolding and are not enqueued by the feature.
- [`VoxelizationPass`](../Packages/com.alexmalyutindev.radiance-cascades-urp/Core/Passes/VoxelizationPass.cs), `Voxelizator`, and the 3D resources implement an experimental voxelization route, but the renderer feature does not create or enqueue that pass. The active GI path is screen-space, not 3D voxel GI.
- The main cascade shader currently binds an SH coefficient buffer for ambient data, but its environment-lighting function returns black before the SH evaluation line. Consequently, the terminal-cascade environment contribution is currently zero.

## Important constraints

- Composition samples `gBuffer[0]` and `gBuffer[2]`, so the current implementation depends on a deferred renderer and the expected G-buffer layout. Accurate G-buffer normal encoding is explicitly noted as requiring a decode path that is not implemented in the composition shader.
- The depth/color prepasses use the camera target descriptor dimensions, while cascade generation also uses scaled camera dimensions and its own padded sizing formulas. Dynamic resolution, render scaling, odd dimensions, and platform-specific texture behavior need explicit validation.
- The min/max depth pass has different downsampling paths for Metal/Vulkan versus other graphics APIs. A code comment already flags incorrect values in the non-Metal/non-Vulkan path.
- The final SH upsample combines bilinear spatial weights with per-probe depth compatibility from mip 0 of the min/max depth texture. A candidate probe is downweighted when its min/max interval does not contain the current pixel's linear eye depth. The depth tolerance is currently fixed at `max(0.01, 2% of surface depth)`; overlapping or overly broad min/max intervals can still blend across an edge.
- Package metadata and the consuming project currently advertise different Unity/URP baselines: package metadata says Unity 2022.3 / URP 14.0.10; the project manifest resolves URP 17.3.0.

See [NOTES.md](../NOTES.md) for a prioritized list of improvements.
