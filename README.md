# Radiance Cascades for Unity URP

A research implementation of screen-space Radiance Cascades global illumination for Unity's Universal Render Pipeline. The active renderer path traces screen-space depth and lighting, stores cascade results in an atlas, converts the result to spherical harmonics (SH), and adds diffuse lighting to the camera color.

This is an experimental implementation, not a general-purpose or production-ready GI solution. The current composition path reads the deferred G-buffer; use a deferred URP renderer.

![Radiance Cascades preview](./Pictures/direction-first-sponza.png)

## In this repository

- The URP renderer feature and its RenderGraph passes are in [`Packages/com.alexmalyutindev.radiance-cascades-urp/Core`](./Packages/com.alexmalyutindev.radiance-cascades-urp/Core).
- The active screen-space tracing and SH compute kernels are in [`RadianceCascades.compute`](./Packages/com.alexmalyutindev.radiance-cascades-urp/Core/Shaders/RadianceCascades.compute).
- The checkout includes example scenes in [`Assets/Scenes`](./Assets/Scenes) and a deferred renderer asset with the feature configured in [`URP-HighFidelity-Renderer.asset`](./Assets/Settings/URP-HighFidelity-Renderer.asset).
- Voxelization and 3D-related code is present as a separate experiment; it is not part of the active renderer-feature path.

## Using the sample

1. Open the project with a Unity version and URP version that you have verified against the package. The package metadata currently declares Unity 2022.3 / URP 14.0.10, while this project's manifest resolves URP 17.3.0; see [NOTES.md](./NOTES.md) before choosing a supported version.
2. Select a deferred URP renderer with `RadianceCascadesFeature` enabled and a valid `RadianceCascadeResources` asset. The included high-fidelity renderer is an example.
3. Enable the `RadianceCascades` volume override in the active Volume profile. Its `RayScale` parameter controls the screen-space ray step scale (clamped to 1–5).
4. Open an example scene, such as `Assets/Scenes/Sponza.unity`, and inspect the result in the Game view.

The renderer feature skips preview cameras and does not enqueue its passes unless the `RadianceCascades` volume component is active.

## Documentation

- [Implementation overview](./docs/implementation.md) — active render path, data products, and boundaries of the current implementation.
- [Improvement notes](./NOTES.md) — prioritized opportunities and known limitations found in the code.

## References

- [Radiance Cascades: A Novel High-Resolution Formal Solution for Multidimensional Non-LTE Radiative Transfer](https://arxiv.org/abs/2408.14425)
- [Youssef-Afella/RadianceCascadesUnity](https://github.com/Youssef-Afella/RadianceCascadesUnity)
- [Radiance Cascades](https://radiance-cascades.com/)

## License

This project is licensed under the MIT License. See [LICENSE](./LICENSE).
