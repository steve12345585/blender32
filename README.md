Blender32 — Blender 5.x for 32-bit Linux (i386)
===============================================

An unofficial community port of Blender main (5.4.0 Alpha) to 32-bit x86
Linux (i386/ILP32), carrying upstream development as of base commit
`2c94f41737bf`.

Blender upstream dropped 32-bit support long ago, and modern Blender
depends on libraries considered impossible on ILP32. This repository
contains the source modifications that make it build, run and render
again — everything needed to reproduce the build is published here.

Status — verified working on i386
---------------------------------

- Full compile and link of Blender 5.4.0 Alpha as a genuine 32-bit ELF
  binary (SSE2 baseline, Pentium 4 / 2001+ era instruction floor)
- Python API, operators, depsgraph evaluation, modifiers, node materials
- `.blend` save and reload round-trips
- **Cycles CPU rendering** — including a working i386 port of the Embree
  ray-tracing kernels compiled through a locally built ISPC compiler
- EEVEE (Vulkan) compiles; requires real GPU hardware for validation

What the port required
----------------------

Blender core (23 files — see `blender32-ilp32-changes.patch` in the
release assets):

- shader_tool: sign-safe scope validity checks (int64_t vs size_t
  diverges on ILP32; invalid scopes compared as valid, corrupting every
  downstream scope walk)
- Vulkan backend: unified view-handle representation (std::variant of
  non-dispatchable handle types collapses to duplicate uint64_t types
  on 32-bit), conversion-operator collision guards
- GPU draw command structures made arch-invariant
- 32-bit shift-overflow guards, file-format header assertions scoped
  to the 64-bit path they test

Dependencies — the larger half of the work:

- The complete Blender dependency superbuild ported to i386: Python,
  LLVM, OpenImageIO, OpenEXR, ffmpeg, TBB, Vulkan, shaderc and the rest,
  all built from source as 32-bit
- ISPC built from source with x86-32 code generation, then Embree 4.4.1
  compiled through it with an SSE2 ISA floor — runtime-verified with
  real ray intersections
- OpenShadingLanguage patched for ILP32 (ustringhash sizing, llvm_util
  overload collisions)
- i386 fixes in gmp, libvpx, x265, tracy and the wayland/vulkan harvest
- Architecture-gated out (upstream x86_64-only by design): OpenUSD,
  OpenImageDenoise, Intel oneAPI/SYCL, CUDA/OptiX/HIP, Jolt physics

Source availability (license compliance)
----------------------------------------

Release `v5.4.0-alpha-i386` carries the complete corresponding source:

- `blender32-main-ilp32-patched-source.tar.xz` — the full patched tree
  including all datafiles
- All 124 dependency source tarballs as individual pristine assets,
  including the GPL/LGPL components (ffmpeg, x264, x265, …)
- `blender32-ilp32-changes.patch` — the port as a standalone patch
  against upstream

Cloning this repository automatically fetches binary datafiles (fonts,
icons, matcaps) from Blender upstream via the committed `.lfsconfig`;
these are unmodified upstream data files.

Upstream and license
--------------------

Blender is free software licensed under the GNU GPL v2 or later;
see `doc/license/` in this tree. Blender and the Blender logo are
trademarks of the Blender Foundation — this is an independent port,
not an official Blender Foundation release. Upstream project:
https://www.blender.org — development: https://projects.blender.org

Binary packages
---------------

The release publishes the compiled build in two forms. We did not need
to do it both ways — we did it anyway, so that anyone forking or
rebuilding can work however suits them:

- blender32_5.4.0~alpha1_i386.deb — self-contained: Blender plus every
  bundled library, Python and datafiles in /opt/blender32. Install and
  run; nothing else required.
- blender32-deps-<name>_..._i386.deb — every dependency as its own
  package (headers + libraries under /opt/blender32/deps/), for anyone
  who wants to fork the build, swap components, or reuse the i386
  dependency stack for other software.

Support this port
-----------------

Frankly, we receive very little in donations towards the work we do.
We publish all of this regardless — the port, the packaging, the
dependency builds — because we have to hope the community will help us
continue to develop for upstream. If the 32-bit port is useful to you,
please consider supporting it:
https://www.paypal.com/donate/?hosted_button_id=U9J63JBQHJSSA
