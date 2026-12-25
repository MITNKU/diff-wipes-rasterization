# Third-Party Notices

This repository is derived from the upstream Inria / Max Planck Institute for Informatics (MPII) `diff-gaussian-rasterization` codebase and contains WIPES-authored modifications and additions.

## WIPES-authored modifications and additions (MITNC-1.1)

To the extent severable and legally licensable by the author, WIPES-authored modifications and original additions are subject to the [MIT + No Capture License (MITNC-1.1)](LICENSE) (`LicenseRef-MITNC-1.1`, source-available, not OSI Open Source).

Copyright (c) 2025-2026 Wenhao Zhang

**Important compatibility note (Gaussian-Splatting License Section 4.2):**
[LICENSE](LICENSE) does **not** relicense upstream Inria / MPII code and does **not** waive or override the non-commercial research and evaluation use limitation in [LICENSE.md](LICENSE.md). For derivative works of the upstream `diff-gaussian-rasterization` software, the non-commercial research and evaluation use limitation of [LICENSE.md](LICENSE.md) continues to apply in addition to the `MITNC-1.1` conditions in [LICENSE](LICENSE).

## diff-gaussian-rasterization (Inria / MPII)

Source files carrying the `Copyright (C) 2023, Inria / GRAPHDECO research group` header (including `CMakeLists.txt`, `setup.py`, `ext.cpp`, `rasterize_points.h`, `rasterize_points.cu`, `diff_wipes_rasterization/__init__.py`, and files under `cuda_rasterizer/`) derive from:

- Upstream repository: https://github.com/graphdeco-inria/diff-gaussian-rasterization
- Upstream license: Gaussian-Splatting License (non-commercial research and evaluation use only)
- Complete license text: [LICENSE.md](LICENSE.md) (included verbatim as required by Section 4.1(b) of the upstream license)
- Upstream licensors identified in `LICENSE.md`: Inria and the Max Planck Institute for Informatics (MPII)

Commercial use of affected upstream components and derivative works requires prior explicit consent from the upstream licensors (`stip-sophia.transfert@inria.fr`). All upstream copyright, patent, trademark, and attribution notices must be retained without modification.

## OpenGL Mathematics (GLM)

The `third_party/glm` submodule points to OpenGL Mathematics (GLM):

- Upstream repository: https://github.com/g-truc/glm
- Upstream license: The Happy Bunny License (Modified MIT License) or the MIT License

Users should retain the upstream GLM copyright and license notices when using or redistributing it.
