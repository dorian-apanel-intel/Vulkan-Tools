# KhronosGroup/Vulkan-Tools

This project provides Vulkan tools and utilities that can assist development by enabling developers to verify their applications correct use of the Vulkan API.

---

## Fork Changes (dapanel/multiple_swapchains)

This fork extends **vkcube** with features for stress-testing multi-swapchain and windowing scenarios. All additions are command-line options; existing behavior is unchanged by default.

### New vkcube options

| Option | Description |
|---|---|
| `--swapchain_count <N>` | Create N swapchains, each in its own window, rendered round-robin. Max is 32. |
| `--swapchain_ops <list>` | Ops each swapchain executes per message-loop iteration. Default: nth prime per swapchain index (1, 2, 3, 5, 7, 11, …). |
| `--acquire_timeout <ns>` | Timeout in nanoseconds for `vkAcquireNextImageKHR` (default: `UINT64_MAX`). On timeout the state machine yields to other swapchains without blocking. |
| `--borderless` | Create windows with `WS_POPUP` style (no title bar/border), useful for exclusive fullscreen testing. |
| `--borderless` + `--width 0` / `--height 0` | Auto-layout: enumerate monitors sorted left-to-right and tile swapchain windows as equal-width columns across them (`HWND_TOPMOST`). |
| `--stupid_transition` | Insert redundant `PRESENT_SRC → COLOR_ATTACHMENT → PRESENT_SRC` layout transitions on the presented image to reproduce driver bugs. |

### Rendering architecture

`demo_draw` is now a 4-state machine (wait\_fence / acquire / submit / present). Each call advances one Vulkan op and returns `true` only when a full frame completes. `--swapchain_ops` controls interleaving granularity below the frame boundary across multiple swapchains.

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
