# KhronosGroup/Vulkan-Tools

This project provides Vulkan tools and utilities that can assist development by enabling developers to verify their applications correct use of the Vulkan API.

---

## Fork Changes (dapanel/threaded_swapchains)

This fork extends **vkcube** with features for stress-testing multi-swapchain and windowing scenarios. All additions are command-line options; existing behavior is unchanged by default.

Branched from `dapanel/multiple_swapchains` (single-threaded round-robin variant).

### New vkcube options

| Option | Description |
|---|---|
| `--swapchain_count <N>` | Create N Vulkan swapchains, each in its own window and its own render thread. Max is 32. |
| `--d3d12_count <N>` | Create N additional D3D12 windows (Windows only), each in its own render thread. Render an animated solid colour (cycling hue). No resource sharing with Vulkan. |
| `--d3d12_first` | Controls D3D12/Vulkan device and swapchain creation order (see table below). |
| `--acquire_timeout <ns>` | Timeout in nanoseconds for `vkAcquireNextImageKHR` (default: `UINT64_MAX`). On timeout the render thread retries without blocking. |
| `--borderless` | Create windows with `WS_POPUP` style (no title bar/border), useful for exclusive fullscreen testing. |
| `--borderless` + `--width 0` / `--height 0` | Auto-layout: enumerate monitors sorted left-to-right and tile swapchain windows as equal-width columns across them (`HWND_TOPMOST`). |
| `--stupid_transition` | Insert redundant `PRESENT_SRC → COLOR_ATTACHMENT → PRESENT_SRC` layout transitions on the presented image to reproduce driver bugs. |

#### `--d3d12_first` creation ordering

| Step | Default (no flag) | `--d3d12_first` |
|---|---|---|
| 1 | Vulkan device | **D3D12 device** |
| 2 | Vulkan global prepare | Vulkan device |
| 3 | **VK swapchain[0]** | Vulkan global prepare |
| 4 | **D3D12 device** | D3D12[0] → VK[0] |
| 5 | VK[1] → D3D12[0] → VK[2] → D3D12[1] … | D3D12[1] → VK[1] … |

Example — 2 Vulkan windows and 2 D3D12 windows running in parallel:
```
vkcube_multithreaded_swapchains.exe --swapchain_count 2 --d3d12_count 2
```

### Rendering architecture

Each swapchain (Vulkan or D3D12) runs on a dedicated Win32 thread (`CreateThread`).

**Vulkan threads** execute a synchronous `demo_draw_frame()` loop: wait-fence → acquire → build commands → submit → present.

Vulkan external-synchronisation requirements are enforced by two `CRITICAL_SECTION` guards:

- **`queue_cs`** — serialises `vkQueueSubmit` and `vkQueuePresentKHR` across all render threads, which share the same `VkQueue` handles.
- **`device_cs`** — serialises `vkCreate*` / `vkDestroy*` / `vkAllocate*` calls made from render threads during swapchain resize.

Swapchain resize is triggered by a `volatile resize_needed` flag set by `WndProc` (WM\_SIZE). The render thread picks it up between frames, drains the queue with `vkQueueWaitIdle` (under `queue_cs`), tears down per-swapchain resources, and recreates the swapchain — all without involving the main message-loop thread.

**D3D12 threads** execute a `d3d12_draw_frame()` loop: wait-fence → reset allocator → clear render target → execute → present → signal fence. Each D3D12 swapchain owns its own `ID3D12CommandQueue`, so no cross-thread serialisation is needed.

### Debug quality

Per-swapchain Vulkan objects are named with a `Swapchain_%u_` prefix for unambiguous identification in validation layer / RenderDoc output. `VK_COMMAND_BUFFER_USAGE_SIMULTANEOUS_USE_BIT` has been removed from draw and image-ownership command buffers.

---

## Intro

The following components are available in this repository:

- [*Mock ICD*](icd/)
- [*Vkcube and Vkcube++ Demo*](cube/)
- [*VulkanInfo*](vulkaninfo/)
- [*Windows Runtime*](windows-runtime-installer/)

## Contact Information
* [Charles Giessen](mailto:charles@lunarg.com)

## Information for Developing or Contributing:

Please see the [CONTRIBUTING.md](CONTRIBUTING.md) file in this repository for more details.
Please see the [GOVERNANCE.md](GOVERNANCE.md) file in this repository for repository management details.

## How to Build and Run

[BUILD.md](BUILD.md) includes directions for building all components as well as running the vkcube demo applications.

## Version Tagging Scheme

Updates to this repository which correspond to a new Vulkan specification release are tagged using the following format: `v<`_`version`_`>` (e.g., `v1.3.266`).

**Note**: Marked version releases have undergone thorough testing but do not imply the same quality level as SDK tags. SDK tags follow the `vulkan-sdk-<`_`version`_`>.<`_`patch`_`>` format (e.g., `vulkan-sdk-1.3.266.0`).

This scheme was adopted following the `1.3.266` Vulkan specification release.

## License
This work is released as open source under a Apache-style license from Khronos including a Khronos copyright.

See LICENSE.txt for a full list of licenses used in this repository.

## Acknowledgements
While this project has been developed primarily by LunarG, Inc., there are many other
companies and individuals making this possible: Valve Corporation, funding
project development; Google providing significant contributions to the validation layers;
Khronos providing oversight and hosting of the project.
