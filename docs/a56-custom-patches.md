# A56 custom Mesa patches

The Mesa patches below are maintained by this fork and applied to
`external/mesa-droidvm` at `cecc0e96d7193c72356a31abb0cc589e4fc0415e`. The
`userland/metal-amd/build.sh` and `userland/metal-amd/host-test.sh` apply the
patches under `userland/metal-amd/patches/mesa/` in sorted order. The AIR
builder reuses or applies its `5xxx` patches, and the GL builder applies its
`5101` patch.

| Patch | Target file / function | Reason or error addressed | Build status |
|---|---|---|---|
| `0008-debug-es3-version.patch` | `src/mesa/main/version.c`, `compute_version_es2()` | Reports every GLES 3.0 extension predicate and `MaxColorAttachments` when ES 3.0 cannot be exposed. Diagnoses `RG E CTX GLES 3.0 context failed: 2` (`ST_CONTEXT_ERROR_BAD_VERSION`) on the Samsung Xclipse 540; it does not change the version decision. | Applies to the pinned Mesa commit; candidate build and phone validation pending. |
| `0001-oneios-darwin-build.patch` | `meson.build`, Darwin libdrm dependency setup | Enables the Darwin guest build to use the pinned libdrm headers and amdgpu library without a system DRM device or system libdrm. | Part of the existing Mesa patch set; host-tested per `docs/building.md` section 9. |
| `0002-amd-rtld-without-libelf.patch` | `src/amd/common/ac_rtld.c`, `ac_rtld_*()` | Provides non-libelf stubs for ACO-only builds where shader binaries are raw and iOS has no libelf. | Part of the existing Mesa patch set; host-tested per `docs/building.md` section 9. |
| `0003-vdrm-darwin-backend.patch` | `src/virtio/vdrm/`, Darwin vdrm transport | Adds the guest's IOKit transport for the virtio-gpu protocol, replacing Linux DRM file-descriptor operations on Darwin. | Part of the existing Mesa patch set; host-tested per `docs/building.md` section 9. |
| `0004-amdgpu-darwin.patch` | `src/amd/common/virtio/amdgpu_virtio.c`, synchronous fence wait | Uses the Darwin vdrm ring-fence wait rather than Linux sync-file descriptors for synchronous command submission. | Part of the existing Mesa patch set; host-tested per `docs/building.md` section 9. |
| `0005-oneios-radeonsi-screen.patch` | `src/gallium/targets/oneios-radeonsi/`, Mesa/Gallium Meson wiring | Builds the standalone RadeonSI screen and `oneios-amdgpu-probe` used by the A56 guest and host tests. | Part of the existing Mesa patch set; host-tested per `docs/building.md` section 9. |
| `0006-aco-no-system-on-ios.patch` | `src/amd/compiler/aco_print_asm.cpp`, `check_print_asm_support()` | Avoids calling the unavailable `system()` API to find CLRX on iOS; this optional disassembler is not used by the iOS build. | Part of the existing Mesa patch set; host-tested per `docs/building.md` section 9. |
| `0007-amdgpu-xclipse540.patch` | `src/amd/`, amdgpu chip identification, info queries and addrlib | Supports Samsung Xclipse 540 (`family 147`, device `0x73a0`, DRM 3.49) over virtio, including older-kernel firmware/memory-query fallbacks and zeroed device-field guards. | Part of the existing Mesa patch set; host-tested per `docs/building.md` section 9. |
| `5001-air-frontend.patch` | `src/compiler/meson.build` | Reaches the copied AIR-to-NIR frontend when the A56 AIR sources are present, without changing builds that omit it. | Part of the existing AIR patch set; host-tested per `docs/building.md` section 9. |
| `5002-air-metal-library.patch` | `meson.options`, Mesa/Gallium Meson files, AIR target | Builds the OneiOS AIR Metal library and its softpipe host test, with optional RadeonSI screen integration for the guest. | Part of the existing AIR patch set; host-tested per `docs/building.md` section 9. |
| `5101-oneios-gl-target.patch` | `src/gallium/meson.build` | Reaches the copied `OneiOSRadeonGL` target when GLES and its sources are enabled, including the RadeonSI guest build. | Part of the existing GL patch set; host-tested per `docs/building.md` section 9. |

The iOS 16.5 / 20F66 SDK stubs and all Apple-derived files stay in ignored
`out/` paths. They are local build inputs and are not included in this registry,
Git, or the workflow artifact.
