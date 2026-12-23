### CMake vcpkg

**You own a build every machine reproduces.** Use this for a broken build, a new or upgraded dependency, a new preset or triplet, or a compiler or standard bump in a CMake project with a vcpkg manifest.

1. Read the build's sources of truth before touching anything: `CMakePresets.json` (configure, build, and test presets), `vcpkg.json` (dependencies, features, `builtin-baseline`, `overrides`), any `vcpkg-configuration.json`, overlay triplets and ports, the vcpkg checkout (a submodule or `VCPKG_ROOT`), and the CI workflow that builds it. Name which preset CI runs on which OS.
2. Reproduce from clean with the preset CI uses: `cmake --preset <p> --fresh`, `cmake --build --preset <p>`, `ctest --preset <p>`. A failure that only happens in a stale `build/` dir is cache drift, not a bug. Say so and stop.
3. Find the first error, not the last. Read the configure log top-down, then the first compiler or linker error. For a vcpkg port failure, read the port's own log under `buildtrees/<port>/` that vcpkg names. Don't edit flags until you can say which step failed and why (the **fix-root-causes** principle skill).
4. Change the manifest, never the machine. A dependency is a `vcpkg.json` entry with the narrowest `features` it needs and `"default-features": false` where the defaults pull in what you don't use. A version pin is an `overrides` entry or a `builtin-baseline` bump, never a hand-installed library or a hard-coded include path. Use `find_package(<Pkg> CONFIG REQUIRED)` and the imported target vcpkg's usage text prints, not `include_directories` and raw library paths.
5. Keep presets and triplets the single source of build settings. A new platform or flag set is a preset that `inherits` from a hidden base, or an overlay triplet, not a `-D` flag in a README or a CI script. Per-target settings go on the target (`target_compile_features`, `target_compile_options`), not into global `CMAKE_CXX_FLAGS`.
6. Verify on every preset CI builds, from clean, plus tests, plus the **cpp-best-practices** sanitizer presets when code changed. A preset you can't run here (a macOS preset on Linux) is reported as not run, with the CI job that covers it, never as passing.
7. Run **Opening a PR**. The body names each dependency added or changed with its features and why, the baseline or override moved, and each preset verified or not run.

**Reply:** what was broken or added, the first error and its cause, the manifest and preset changes, and the result of each preset (ran and passed, or not run and why).
