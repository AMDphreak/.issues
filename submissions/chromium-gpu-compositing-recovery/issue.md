After a transient GPU reset (for example Windows TDR `LiveKernelEvent 117/1a8/1b8` or a brief driver restart), Chromium and Electron embedders can fall back to software/WARP compositing and remain stuck there permanently until the entire browser process is restarted.

## Root Cause

Four separate one-way latches prevent re-acquiring hardware compositing even after the GPU driver recovers cleanly:

1. `GpuDataManagerImplPrivate::FallBackToNextGpuMode()` (`content/browser/gpu/gpu_data_manager_impl_private.cc`) permanently pops entries from `fallback_modes_`.
2. `GpuDataManagerImplPrivate::gpu_crash_limit_reached_` and `disable_gpu_compositing_` (`SetGpuCompositingDisabled()`) are one-way latches.
3. `VizProcessTransportFactory::is_gpu_compositing_disabled_` (`content/browser/compositor/viz_process_transport_factory.cc`) is a one-way latch.
4. `CompositingModeReporterImpl::SetUsingSoftwareCompositing()` (`components/viz/host/compositing_mode_reporter_impl.cc`) and `viz.mojom.CompositingModeWatcher` have no hardware-restore signal, so `RenderThreadImpl::is_gpu_compositing_disabled_` (`content/renderer/render_thread_impl.cc`) stays `true` forever.

## Proposed Fix

Add a bounded, cooldown-gated hardware compositing re-acquisition path behind `features::kGpuCompositingRecovery` (`gpu/config/gpu_finch_features.{h,cc}`):

- Save the active hardware `GpuMode` and software fallback tail when `FallBackToNextGpuModeDueToCrash()` transitions out of hardware mode, and schedule recovery on both crash-limit fallback and transient `SetGpuCompositingDisabled()` calls.
- Retry with exponential backoff (`30s`, `2m`, `8m`; capped at `10m`) up to `3` attempts; reset the attempt counter only after `10m` of stable hardware compositing.
- Preserve permanent fallback for `--disable-gpu`, explicit `DisableHardwareAcceleration()`, SwiftShader-for-WebGL flags, blocklist/capability rejections in `UpdateGpuFeatureInfo()` and `VizProcessTransportFactory`, `DidFailInitialize()`, and Android/ChromeOS/Fuchsia.
- On retry, cleanly shut down any software or wedged GPU process (`ForceShutdown()`), restore `GpuMode` and `fallback_modes_`, notify watchers via `CompositingModeWatcher::CompositingModeRestoredToHardware()`, and recreate compositor `LayerTreeFrameSink`s.

## Implementation & Verification

- Local Chromium branch: `A:\code\chromium\src`, branch `gpu-compositing-recovery` (commit `070b309d03`, base `07b4f15336dd` / `162.0.8251.0`).
- Local Electron patch branch: `A:\code\github.com\AMDphreak\.forks\electron`, branch `fix/gpu-compositing-recovery` (commit `b9c49c7`, `patches/chromium/fix_reacquire_hardware_gpu_compositing_after_transient_fallback.patch`).
- Also fixes `OnGpuBlocked()` passing `gpu_feature_info_` by const-ref into `UpdateGpuFeatureInfo()` (aliasing overwrite with `ComputeGpuFeatureInfoWithNoGpu()`) and tracks `has_synthetic_no_gpu_feature_info_` so synthetic all-disabled info never poisons `gpu_feature_info_for_hardware_gpu_`.
- Verified locally with VS 2022 `17.14.47`, Windows SDK `10.0.28000.3231`, `treat_warnings_as_errors=false`:
  - `viz_unittests --gtest_filter="CompositingModeReporterImplTest.*"`: `1/1 passed` (`50 ms`).
  - `content_unittests --gtest_filter="GpuDataManagerImplPrivate*"`: `56 passed, 1 skipped` (`0 failed`, including all 11 new `GpuDataManagerImplPrivateRecoveryTest.*` tests).
