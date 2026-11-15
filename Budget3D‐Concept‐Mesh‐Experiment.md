# Budget3D concept-to-mesh experiment

**2026-11-15: preflight complete; generation blocked. No Budget3D gun mesh has been produced or accepted.**

[Full reproducible experiment record, exact source pin, input hash, license/resource review and comparison gates](https://github.com/Herbertofury/Advent-of-Ascension/blob/main/docs/Budget3D-Concept-Mesh-Experiment.md) · [Existing Discharge study](Concept-to-Mesh-Discharge-Study)

## Verified findings

- The [official project page](https://budgetany.github.io/budget3d/) presents pre-rendered 36-view examples, not a new-concept upload/generation interface.
- [Pinned Budget3D source](https://github.com/BudgetAny/Budget3D/tree/31bc02c0a30b245fbccc74dc7f550e1945df0b84) produces Gaussian-splat PLY files, not polygon meshes. A separate validated surface extraction, topology/UV cleanup and rig are required.
- The documented setup uses Python 3.10+ and CUDA. Its CLI contains a CPU fallback, but complete CPU inference has not been validated here. This cloud executor has no NVIDIA device or PyTorch and insufficient verified spare capacity for the multi-model experiment. No online GPU workstation was available.
- Code and weights have separate licenses. DINOv3 has custom terms/access requirements; the actual default VAE is FLUX.2-klein-4B (Apache-2.0), not FLUX.2-dev. No weights were downloaded.

## Same-input comparison

The existing 2172×724 Discharge trial PNG was inspected and hashed. Reuse it to compare Turbo budgets 1.0, 0.7 and 0.4 with fixed seed42; retain the emitted conditioning image to detect clipping of this long silhouette. The previous TRELLIS result had115,136 triangles but failed three-port fidelity, UV and welded-topology checks. Its recorded CPU elapsed time is not comparable with vendor GPU sampling-only benchmarks.

Compare matched six-view fidelity, intended openings and cavities, material preservation, separate moving parts, repair time, final mesh budget, native hand fit/animation and frame times. Preserve raw splats and conversion settings. Do not call point counts triangle counts or prerecorded examples an AoA generation.

**Decision: winner undecided. Keep the current authored method until a real comparison demonstrates improvement. Preserve old evidence; do not delete working assets or promote an untested generator.**

Next: obtain an adequately provisioned authorized executor, complete exact dependency/model-access checks, then run generation and prove a usable splat-to-mesh route. This is an open experiment, not a completed weapon.


## SuGaR conversion lead: unproven

[SuGaR](https://github.com/Anttwo/SuGaR) can export textured OBJ, but its documented route expects a COLMAP scene and vanilla 3DGS checkpoint. Code inspection confirms camera/image loading, a checkpoint directory layout and CUDA allocations. A standalone Budget3D PLY is not enough; SH attributes, coordinates, cameras and images still require an adapter and actual compatibility tests. Synthetic views would not be independent ground truth.

Its low-poly preset targets 200,000 vertices, not a game-ready weapon budget. It uses an older CUDA/compiler stack and documents Windows path limitations. Its [license](https://github.com/Anttwo/SuGaR/blob/7c10c4ae4a267dece512f5c7f40ed212a0a2ab44/LICENSE.md) restricts use to noncommercial research/evaluation without further consent; production reuse and asset-distribution rights must not be assumed.

Reviewed pin: `7c10c4ae4a267dece512f5c7f40ed212a0a2ab44`. No installation, execution or conversion performed. [Detailed source-backed compatibility review](https://github.com/Herbertofury/Advent-of-Ascension/blob/main/docs/Budget3D-Concept-Mesh-Experiment.md#sugar-conversion-lead-unproven-not-a-drop-in-converter). Winner remains undecided.
