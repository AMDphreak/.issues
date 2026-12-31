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

## Draft Implementation & Verification Plan

- Local Chromium branch: `A:\code\chromium\src`, branch `gpu-compositing-recovery` (commit `7c3f38b493`, base `07b4f15336dd` / `162.0.8251.0`).
- Local Electron patch branch: `A:\code\github.com\AMDphreak\.forks\electron`, branch `fix/gpu-compositing-recovery` (commit `a1f5899`, `patches/chromium/fix_reacquire_hardware_gpu_compositing_after_transient_fallback.patch`).
- Unit tests written in `content_unittests` (`GpuDataManagerImplPrivateRecoveryTest.*`, 11 tests) and `viz_unittests` (`CompositingModeReporterImplTest.FallbackAndRestoreNotifyWatchers`). Pending Windows 11 SDK `10.0.28000.x` install to compile and run locally.
