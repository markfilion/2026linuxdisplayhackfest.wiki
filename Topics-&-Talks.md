Please add topics of interest for the 2026 Hackfest.

[2025 Hackfest Topics](https://github.com/hwentland/2025linuxdisplayhackfest/wiki/Topics-&-Talks)

-----

### DP aux

introduce dp-aux transactions to serialize traffic on the aux channels (ie: fw update interfering with link training) (louis,sean) (current goal: PoC before hackfest)

### Backlight

introduce backlight property (louis, sean, mario)

### Surface DP link training capabilities and information 

Köry Maincent

- Introduce Link training properties.
- Discuss about the needs of such properties and the implementation.

### KMS Colorop
Harry Wentland
- CSC colorop
- End-to-End video HW composition using pre-blend colorops & 3DLUT
- range and precision (severe compression/expansion of values in colorops)
- debugability - visualizing programmed colorops

Uma Shankar

- Pipe/post-blend color management
- Introduction of histogram as a colorop in color pipeline
- Usage of post blend 3d LUT
- Segmented/PWL LUTS

### End-to-End HW Composition
Harry Wentland
- HW Composition in Browsers (Firefox & Chromium) requires fractional-scaling-v2

### DRM bridge hotplug

Luca Ceresoli
- Status update, open issues
- Ideas for the missing steps, discussion

### 2D Acceleration

Paul Kocialkowski

Discuss a design proposal for (generic) 2D acceleration support in DRM and userspace.

### Atomic commit, KMS API

Michel Dänzer

- Follow-up on atomic commit deadline from the 2025 hackfest. I wrote
patches for the kernel and mutter.

- Does the KMS API need changes to allow compositors to keep 1000+ Hz
displays fed with fresh frames?

Leo Li

- Follow-up on VRR api to allow compositors to limit min/max Hz
- Deferred DRM vblank on/off handling

Nicolas Frattaroli

- Has a VRR api and implementation (including KUnit tests and HDMI QMS) with limit min/max Hz in a local branch, almost ready to send out
- link bpc series spawned some discussion around the need for a KMS atomic feedback API
  - link bpc would've been an immutable property that's updated after modeset complete; needed because hw needs to figure out its constraints during modeset
  - KDE would like to know the output bit depths supported by a list of modes to present this in a GUI to the user
  - atomic test commits don't work for that

Mitul

- Content match refresh rate to address fractional CVT timings

Uma Shankar

- KMS error reporting to userspace
- Status of current implementation in driver and userspace
- Converge on error codes from kernel
- Finalize next steps and plan for fallback and act on reported errors

Chaitanya

- Smooth Sync - Feature to smoothen edges across tear boundary in Async Flip

Ankit

- API for userspace to know of crtc/planes combined internally in driver
- Can help on making and choosing optimum crtc for certain workloads

### Explicit selection of color depth and format

Alex Goins

- Discuss need for explicit client selection of BPC and RGB/YUV.

Timur Kristóf

- In addition to selecting an explicit BPC and RGB/YUV, we also need a way for the compositor to query what is currently used. Currently the user experience can be quite misleading, for example the user can enable 10-bit color and has no way to know if that's actually used or not.


Nicolas Frattaroli

- [The "color format" series](https://lore.kernel.org/dri-devel/20260423-color-format-v14-0-449a419ccbd4@collabora.com/) implements RGB-YUV switching. This doesn't need a new approach figured out, just the Intel/AMD implementations need reviews.
- Prior art for finding the actual output bpc, rejected due to perceived lack of use-case: [link bpc](https://lore.kernel.org/all/20260330-link-bpc-v6-0-ff124af93e48@collabora.com/T/).

### wayland color-management SMPTE ST 2094-50 tone mapping

Sebastian Wick

- Discuss the possibility of including ST 2094-50 tone mapping metadata in the wayland protocol for transparent HDR offloading without visual differences

### Native DisplayID

Vidith Madhu

- Discuss motivation for Native DisplayID support in core DRM (certification, consumer display support)
- Address testing/validation concerns
- High-level proposal for changes to support Native DisplayID

### Color Pipeline Bypass

Alex Goins

- Bypassing the NVIDIA color pipeline comes with significant constraints: only 1 plane, no hardware cursor, no FP16 inputs (or output must also be FP16), so the color pipeline API's default "Bypass" pipeline is not suitable for truly bypassing the NVIDIA color pipeline.
- The NVIDIA color pipeline involves precision bottlenecks which may necessitate truly bypassing it in some situations.
- How to expose "true bypass mode" ?


### Regional CRCs

Naseer Ahmed

- Proposal to add an interface to configure Regional CRCs to support Telltales
- Telltales are safety critical icons on automotive dashboards - CRCs can be used to monitor their integrity
- Modern automotive UIs are complex and we would like the client to configure these telltale regions


### Per plane scaling capabilities

Naseer Ahmed

- Several display controllers now have overlays of mixed capabilities - some support scaling and some don't
- While the test commit can be used iteratively to check if a scaling fit is possible, it would be good to expose scaler capabilities as a per plane property so that the compositors can plan their plane composition better

### FreeSync HDR

Xaver Hugl

Many gaming-oriented displays support the FreeSync HDR mode, which has advantages over the normal BT2020+PQ HDR mode. This needs
- drivers to do the correct signaling
- a KMS API to enable this mode
- code to get the relevant data from the AMD VSDB / ideally documentation from AMD

### Slowness due to broken dirty tracking

Timur Kristóf

- Dirty state tracking is broken in many DRM drivers, amdgpu among them. Re-uploading state is incredibly slow and can take 8~16 ms, especially when the plane configuration changes.
- Test-only commits are meant to be lightweight, but in practice they can be slow too.
- Can we do something about this? Is there a possibility to develop a solution that can be shared across different DRM drivers or does each driver need to fix it individually?

### Bandwidth allocation on DP MST hubs

Timur Kristóf

- DP MST hubs may have a different bandwidth limit than the DP connector they are connected to. That limit may be lower than the sum of the bandwidth needed by all connected displays (or even one connected display), ie. the hub may not be able to drive all displays at their best modes.
- Currently, neither amdgpu nor compositors can handle this gracefully. For example if you plug in two 4K 144Hz monitors into an MST hub, it's a disaster.
- Are there any DRM drivers that can handle this correctly? If yes, can we share a solution?

### Tiled Displays

Alex Goins

- Tiled displays are currently treated as independent drm_connectors
- Per-connector TILE property gives read-only information about tiled displays, but no enforcement
- Tiles with mismatched configs may prevent display from working, i.e. one tile disabled, or tiles with different BPC

### Media Playback Judder

Uma Shankar/Naveen

- Issue of inconsistent frame times for video frames (Ex: 24fps video on 60Hz sink)
- Implementation and handling of the issue in compositor