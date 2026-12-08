# MacBox GDK on Apple Silicon macOS

MacBox GDK runs Xbox Series X|S (GDK) executables on Apple Silicon Macs under Rosetta 2 + patched x86_64 CrossOver Wine, translating D3D12.X directly to **Apple Metal** (`MACBOX_GPU=metal`) or via Apple's D3DMetal (`MACBOX_GPU=d3d12`).

## Setup

Run `./setup.sh` from the repository root on macOS 15+ (Apple Silicon):
1. Installs required build tools via Homebrew (`rustup`, `llvm`, `lld`, `mingw-w64`, `bison`, `flex`, `pkgconf`).
2. Installs the pinned Rust toolchain and `x86_64-pc-windows-gnullvm` target.
3. Builds x86_64 dependencies (`tools/macos/build-deps.sh`) and patched CrossOver Wine (`tools/macos/build-crossover-wine.sh`) with SDL2 controller support and the compatibility patches in `tools/macos/patches/` (virtual-memory fixes, `NtQueryDirectoryObject` restart-byte fix, skipping the WASAPI CoreAudio event timer for polling streams, and following the macOS default audio output device on live device switches).
4. Extracts `D3DMetal.framework` (and `libmetalirconverter.dylib`) from Apple's Game Porting Toolkit `.dmg`.
5. Signs Wine's loader (`bin/wine` and `lib/wine/x86_64-unix/wine`) ad hoc, because MetalFX temporal upscaling needs a process with a valid code signature.
6. Builds `gdk-run.exe`.

To verify the CoreAudio timer patch, run `tools/macos/tests/coreaudio-event-timer.sh`
with MinGW-w64 installed and a default audio output device available. Set
`WINE` to test a specific CrossOver executable. Pass `--expect-unpatched` to
check the original timer counts on an unpatched CrossOver 26.3.0 runtime.

## Running a GDK Executable

`tools/macos/run.sh` defaults to `MACBOX_GPU=metal`, builds `target/metal` automatically if missing or outdated, wires `MACBOX_METAL_DLL`, `MACBOX_MSC_LIB`, `WINEDLLPATH`, and `MACBOX_METAL_CACHE`, sets Apple Silicon RDNA2/D3D12.X compatibility defaults, keeps the default Wine prefix outside the repository (`~/Library/Caches/macbox-gdk/wineprefix`), and converts POSIX `/...` paths in arguments and `MACBOX_*` variables to Wine `Z:\...` paths:

```bash
# Default (Series S profile, native Metal)
tools/macos/run.sh run --execute /path/to/your/gdk-title/your_title.exe

# Series X profile
tools/macos/run.sh run --execute /path/to/your/gdk-title/your_title.exe --console series-x
```

To rebuild the native Metal bridge manually:

```bash
sh tools/macos/metal-bridge.sh target/metal tools/macos/gnullvm-cc.sh
```

This builds `target/metal/x86_64-unix/macbox_metal.so` and `target/metal/x86_64-windows/macbox_metal.dll`. If you invoke `gdk-run.exe` directly under Wine without `tools/macos/run.sh`, set `MACBOX_GPU=metal`, `WINEDLLPATH=/path/to/target/metal`, `MACBOX_METAL_DLL=Z:\path\to\target\metal\x86_64-windows\macbox_metal.dll`, and `MACBOX_MSC_LIB=/path/to/libmetalirconverter.dylib`.

## Key Environment Variables

| Variable | Effect |
|---|---|
| `MACBOX_GPU=metal` | Use the native Metal backend (`tools/macos/run.sh` default; set `d3d12` for D3DMetal) |
| `MACBOX_BCPACK_TABLES=<file>` | Optional override path for BCPack constant tables (defaults to bundled format tables) |
| `MACBOX_CACHE_DIR=<dir>` | Override shader/pipeline cache directory (must be outside this repository) |
| `MACBOX_SKIP_PIPELINES=<hash,...>` | Leave out pipelines that use these shaders (16-digit hashes), e.g. to drop an effect that renders wrongly. A workaround, not a fix |
| `MACBOX_DATA_DIR=<dir>` | Override persistent save-data directory (must be outside this repository) |
| `MACBOX_FAULT_TRACKING=0\|1` | Write-watch page tracking (`tools/macos/run.sh` defaults to `1` on macOS 27+ and `0` on macOS 26.x, where Rosetta cannot resume cross-page 32-byte AVX stores) |
| `MACBOX_NMT_PAGES=<rules>` | Fewer guarded pages via staged copy tracking: `count`, `copies`, `views`, `heaps` (picture risk), or `1` = `count,copies,views`. `tools/macos/run.sh` defaults to `1` with fault tracking on (macOS 27+) and the Metal backend; `0`/`off` guards everything as before |
| `MACBOX_FIDELITYFX_SPATIAL=0` | Disable the native MetalFX stand-in and run the title's own FidelityFX binaries (`DeserializeComputePipelineStateX` currently returns `E_NOTIMPL`; use `MACBOX_FIDELITYFX_METALFX` to choose the upscaler mode) |
| `MACBOX_FIDELITYFX_METALFX=temporal\|spatial\|bilinear` | Select the MetalFX upscaler backend (`temporal` default: `MTLFXTemporalScaler` with Halton jitter; `spatial`: `MTLFXSpatialScaler`; `bilinear`: compute fallback). Temporal needs Wine's loader to have a valid code signature, which `setup.sh` gives it. Without one the bridge uses the spatial scaler and says why, but the title still jitters its frames for temporal, so the image shimmers until `./setup.sh` is run or `spatial` is set |
| `MACBOX_METALFX_SHARPNESS=<0..1>` | Optional perceptual RCAS post-upscale sharpening strength (default `0`, or title-requested sharpness when non-zero) |
| `MACBOX_METAL_STRETCH=1` | Stretch presented frame to fill the drawable instead of aspect-preserving letterboxing |
| `MACBOX_METAL_RETINA=0\|1` | `1`: the Metal layer takes the window's screen scale, so on Retina displays the drawable matches the window's pixels and the picture is not upscaled again by the system. `0`: the layer keeps scale 1. Unset: `1`, except on Macs whose Metal working set (`recommendedMaxWorkingSetSize`) is under 24 GiB, where the larger drawable and its render targets cost memory they do not have (#44). |
| `MACBOX_COMPUTE_BUDGET_MS=<ms>` | Live-gameplay per-frame wait budget for newly compiled compute pipelines (adaptive default: `100` ms on first use when `<= 8` pipelines are queued, dropping to `20` ms during bursts or on repeat frames; setting this fixes an exact budget) |
| `MACBOX_GRAPHICS_BUDGET_MS=<ms>` | Live-gameplay per-frame wait budget for newly compiled graphics pipelines (adaptive default: `80` ms on first use when `<= 8` pipelines are queued, dropping to `12` ms during bursts or on repeat frames; setting this fixes an exact budget) |
| `MACBOX_WINDOW_MAX=<WxH>` | Maximum initial window size (e.g. `1280x720`) |
| `MACBOX_PRESENT_PLANE=<n>` | Override presented swapchain plane index (Series S multi-plane defaults to plane `0`) |
| `MACBOX_PRESENT_COMPOSITE=0\|1` | Force overlay plane compositing off or on (Series S defaults to `1`) |
| `MACBOX_SCREEN_PASS_WAIT=<sec>` | Wait budget in seconds for full-screen pipelines (default `15`, `0` disables) |
| `MACBOX_BVH_BUILDER=0\|1` | Toggle ray-tracing BVH builder execution (`tools/macos/run.sh` defaults to `1`) |
| `MACBOX_METAL_STATS=1\|2\|3` | Hardware Metal profiler (`1`: counters, `2`: GPU pass timings, `3`: per-pipeline compute timing). At any level, a `metal frame times` line every 5 s lists each frame's present-to-present time in ms; the `metal frame summary` line always carries their p50/p95/p99, maximum and count over 100 ms |
| `MACBOX_WALK_PARTIAL=auto` | Opt-in: a wave64 compute program without atomics or LDS whose walk is not exact everywhere is opened only around the reads that opening makes exact, when that hands another lane's value over and leaves the walked code exact (unset: such programs translate as they stand). Part of the translation cache key, so changing it re-translates once |
| `MACBOX_TITLE_ARGV=1` | Give the title `argv` = its exe plus the arguments after `--`, in place of MacBox's own command line |
| `MACBOX_METAL_FRAME_TRACE=1` | Log per-present CPU work, pending pipeline requests, and cumulative Metal archive counters |
| `MACBOX_METAL_AMORTIZE_VIEW_PRUNE=1` | Sweep a large placed-texture descriptor cache shard again only after it grows. Frame summaries with Metal stats report the sweep count and combined CPU milliseconds spent sweeping per rendered frame. Off by default. |
| `MACBOX_METAL_CLEAN_VERIFY=1\|alternate` | Check previously zero texture pages against zero bytes before computing their hash, and skip upload planning after unchanged rechecks of fully initialized views. `alternate` repeats 30-second off/on/on/off blocks from the first presentation. A summary with `fast_verify_frames` between zero and `verify_frames` spans a transition. |
| `MACBOX_METAL_FPS_OVERLAY=0` | Disable the Metal present FPS HUD overlay |
| `MACBOX_METAL_SAMPLED_MIP_DROP=0\|1\|2` | Omit up to two finest mip levels from eligible read-only compressed 2D textures at least 512 pixels wide and tall. Defaults to `0` (full detail). Values `1` and `2` lower texture detail to save device memory. Explicit texture copies materialize omitted levels on demand. |
| `MACBOX_METAL_CACHE=<dir>` | Override sharded `MTLBinaryArchive` cache directory |
| `MACBOX_METAL_NO_CACHE=1` | Disable `MTLBinaryArchive` persistence |
| `MACBOX_METAL_SERIAL_COMPUTE=direct\|pipeline\|1\|0` | Compute encoder sync mode (default `direct`: barrier on direct-dispatch pipeline switches, indirect dispatches overlap until the title's barrier; `pipeline`: barrier on every pipeline switch; `1`: strict serial; `0`: concurrent) |
| `MACBOX_METAL_PER_CB_RESIDENCY=0` | Attach `MTLResidencySet` to `MTLCommandQueue` instead of per command buffer via `useResidencySet:` (default per-CB) |
| `MACBOX_PHYSICAL_MAP_STATS=0\|1` | `1`: log a `physical section mapping` line per XMem physical-page section every 5 s while the title maps pages: MiB mapped now, peak and ever mapped, and how many 64 MiB and 256 MiB chunks hold a mapped page now and at peak (default `0`). |
| `MACBOX_METAL_TEX_HEAPS=1` | Private textures in shared 32 MiB heaps again (default: each its own allocation, in the small residency set that also holds the wraps of title memory) |
| `MACBOX_METAL_RT_COMPRESS=1` | Omit speculative `MTLTextureUsageShaderWrite` on pure render targets so Apple7–9 GPUs retain lossless TBDR render-target compression |
| `MACBOX_METAL_MESH_RECORDS_1D=0\|1` | Indirect mesh records whose x group count is nonzero run as `(x, 1, 1)` even when the record leaves y or z at 0 (default `1`); `0` restores the earlier rule, under which such a record ran empty |
| `MACBOX_METAL_FAST_IR=0\|1\|2` | Metal Shader Converter instrumentation level (`tools/macos/run.sh` defaults to `1`: drops loop-yield / redundant bounds checks while keeping LOD clamps, position invariance, and coherent views) |
| `MACBOX_METAL_BOUNDS_SHADERS=<hash>[,<hash>...]\|*` | Compute shaders (the first 16 hex digits of the BLAKE3 hash of the title's shader container) that keep the converter's bounds checks at any `MACBOX_METAL_FAST_IR` level, for programs that read past a buffer's end and need D3D12's zeros there; `*` = every compute shader |
| `MACBOX_TRANSLATE_CLZERO=0\|1` | Toggle PE load-time translation of AMD `clzero` clear loops on hosts without `CLZERO` (auto-enabled on Rosetta / non-AMD hosts) |
| `MACBOX_REWRITE_TRAPS=0` | Keep emulating trapped AMD-only instructions instead of rewriting each site at its first trap (`monitorx`, `mwaitx`, `rdpru`, single `clwb`, `insertq`; default on) |
| `MACBOX_FAST_MATH=0\|1` | Toggle fast-math lowering in `gdk-shader` (`tools/macos/run.sh` defaults to `1`) |
| `MACBOX_METAL_STAGING_CACHE_MIB=<n>` | Idle texture upload staging budget in MiB (default and maximum `256`, rounded down to 8 MiB chunks; `0` disables reuse of idle staging chunks). In-flight uploads retain their buffers until completion. `MACBOX_METAL_STATS=1` reports idle MiB, reuse counts, and new staging buffers. |
| `MACBOX_FAST_FLUSH=0\|1` | Skip redundant 32-bit denormal flushes in `gdk-shader` (`tools/macos/run.sh` defaults to `1`) |
| `MACBOX_SHADER_CLEAN=0\|1` | Toggle IR cleanup passes in `gdk-shader` (`tools/macos/run.sh` defaults to `1`) |
| `MACBOX_UAV_SIZE_LEVEL0=0\|1` | Query mip level 0 for writable image dimensions on Metal (`tools/macos/run.sh` defaults to `1`) |
| `MACBOX_AUDIO_FOLLOW_DEFAULT=0` | Pin CoreAudio render streams to the startup `AudioDeviceID` (`kAudioUnitSubType_HALOutput`) instead of following macOS default output changes (`kAudioUnitSubType_DefaultOutput`) |
| `MACBOX_EFFICIENCY_MODE=1` | Keep Windows process power-throttling (`EXECUTION_SPEED` / EcoQoS) enabled instead of opting out at startup |
| `MACBOX_PROCESS_PRIORITY=normal` | Keep normal Windows process priority instead of elevating to `ABOVE_NORMAL_PRIORITY_CLASS` |
| `MACBOX_APU_ASYNC=0` | Decode `XApu` Opus commands synchronously on the caller's thread instead of the default 4-worker sharded async pool (`MACBOX_APU_WORKERS=<n>` sets worker count, up to 8) |
| `MACBOX_DSP_ASYNC=0` | Compute `chad.dll` mono DSP convolutions synchronously on the caller's thread instead of the default dedicated async DSP worker |
| `MACBOX_AUDIO_PRIORITY=0` | Disable `THREAD_PRIORITY_HIGHEST` and macOS Mach scheduling promotion (`THREAD_TIME_CONSTRAINT_POLICY` for the audio mixer, `THREAD_PRECEDENCE_POLICY` for APU/DSP/XMA workers; set `MACBOX_AUDIO_RT=0` to disable only the real-time policy) |
| `MACBOX_AUDIO_DIAG=1` | Log per-2.5 s audio mixer rate (`XApuGetResultCount` Hz), Opus/DSP timings, and audio thread priority elevation status |
| `MACBOX_KEYS=<spec>` | Timed key presses (`<sec>:<Key>[:<hold_sec>],...`, e.g. `16:Enter:0.4`) |
| `MACBOX_LOG=<level>` | Log verbosity (`warn`, `info`, `debug`) |
| `MACBOX_DIAGNOSTICS=1` | Build `tools/macos/run.sh` with the `diagnostics` Cargo feature |

## Controllers

Wine is built with SDL2 (`tools/macos/build-deps.sh`). Wireless Xbox controllers work out of the box. For DualShock 4 / DualSense controllers, if HID input conflicts with SDL2, disable hidraw in the Wine prefix registry (`HKLM\System\CurrentControlSet\Services\WineBus` → `DisableHidraw = 1`).

A Wine built without SDL2 (on macOS, only the IOHID bus) lists a DualSense as a plain HID gamepad, and XInput then has no pad. MacBox reads DualSense and DualSense Edge pads through HID itself in that case: an XInput slot with no pad takes the next such pad (cross A, circle B, square X, triangle Y, options Menu, create and the touchpad View; no rumble). `MACBOX_HID_PADS=0` turns this off.

## Running Tests Under Wine

```bash
# Host-native unit tests and static asset/compliance policy
cargo test --workspace
cargo xtask policy

# Synthetic Metal GPU backend tests under Wine
tools/macos/test-metal.sh
```

The Metal test runner requires the local bridge, Wine, a shader compiler and Apple's Metal Shader Converter. It checks the full test count and reports missing hardware cases as failures. Set `WINE` for a custom Wine build; its `lib/wine/x86_64-unix/wine` loader must have a valid code signature (an ad hoc one, `codesign -f -s -`, is enough), or the runner stops. For a separately installed toolkit, set `DXC_LIB` and `MACBOX_MSC_LIB` to its compiler and converter libraries.

To check Wine's NT object-directory enumeration under Rosetta, run the synthetic probe:

```bash
tools/macos/tests/query-directory.sh
```

The probe checks continuation, end-of-directory, and restart when the Windows x64 caller leaves a nonzero padding byte next to the restart flag.

### Per-present frame timing

Set `MACBOX_LOG=info MACBOX_METAL_FRAME_TRACE=1` to emit a `metal frame trace`
line per present after the first. `frame_us` measures the elapsed time between
consecutive presents. `list_us` sums the time in instrumented command-list
recording, including pipeline waits inside those calls. `pipeline_ready_us`
measures requests that found an unfinished pipeline at entry. `submit_us`
measures CPU time spent handing off nonempty command batches to Metal. Work on
different threads can overlap, and events near the sampling boundary can appear
in the adjacent interval. These sums need not add up to `frame_us`.

`archive_hits_total` and `archive_misses_total` are process totals. A run with
no archive shards to read can compile pipelines without recording archive
misses. `completed` is the latest completed Metal command-buffer serial.
`MACBOX_METAL_STATS=1` also enables the bridge's long GPU-idle diagnostics,
including the elapsed time between committing a buffer and its GPU start.
