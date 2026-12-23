---
name: cpp-best-practices
description: Modern C++ (C++20/23) best practices. Use when reading or editing any C++ source or header.
paths: ["**/*.cpp", "**/*.cc", "**/*.cxx", "**/*.hpp", "**/*.hh", "**/*.h", "**/*.ipp"]
disable-model-invocation: true
---

# C++ best practices

Apply the **type-system-discipline** principle skill first. Match the standard the project's CMake sets (`CMAKE_CXX_STANDARD` or `target_compile_features`). Never raise it to use a feature.

| Rule | Summary |
|------|---------|
| One owner per resource | Every resource (memory, file, lock, handle, thread) belongs to one object whose destructor releases it. No naked `new`/`delete`, no `malloc`. Wrap a C handle in `std::unique_ptr<T, Deleter>` at the line that acquires it. |
| Rule of zero | A class that owns through members (`std::vector`, `std::unique_ptr`, `std::string`) declares none of the five special members. Declare them only in the one class that wraps a raw resource, and then declare all five or `= delete` the copies. |
| `unique_ptr` by default | `std::shared_ptr` only when lifetime is truly shared and you can name the second owner. A `shared_ptr` that never has a second owner is a `unique_ptr` with a refcount tax. |
| Parameters say ownership | Read-only: `const T&`, or by value for cheap types (`int`, `std::string_view`, `std::span`). Sink: by value, then `std::move` into place. Transfer: `std::unique_ptr<T>` by value. Optional borrow: `T*`. Never `const std::unique_ptr<T>&`. |
| Views never outlive | `std::string_view`, `std::span`, iterators, and references are borrows. Never store one in a member, return one into a temporary, or keep one across a call that can reallocate its source. A view member needs a comment-free proof: the owner is a member declared before it. |
| Move correctly | `std::move` only casts. After a move, the source is valid but unspecified: assign to it or destroy it, nothing else. Move constructors and move assignment are `noexcept`, or `std::vector` copies on growth. Never `std::move` a return value of a local (it blocks NRVO). |
| Value types over pointers | Prefer values and `std::optional<T>` to heap pointers. Prefer `std::variant` and `std::visit` to a class hierarchy when the set of alternatives is closed. Make illegal states unrepresentable, as in the principle skill. |
| Errors in the type | Expected failures return `std::expected<T, E>` (C++23) or `std::optional<T>`. Exceptions only for failures the caller cannot handle locally, and only where the project already uses them. Mark everything that cannot throw `noexcept`. `[[nodiscard]]` on every function whose result must be checked. |
| `const` and `constexpr` | `const` by default for locals, members, and methods. Compute at compile time with `constexpr`/`consteval` when inputs are known. `static_assert` the invariants the type system can't express. |
| Concepts over SFINAE | Constrain templates with `requires` and standard concepts (`std::integral`, `std::ranges::range`). No `enable_if`. A template error should name the unmet concept, not a page of substitution failures. |
| No undefined behavior | No signed overflow, out-of-bounds access, uninitialized reads, dangling references, strict-aliasing casts (`std::bit_cast` instead of `reinterpret_cast` for type punning), or data races. Initialize every variable at declaration. Prefer `.at()` or a checked span in non-hot code. |
| Concurrency | Prefer no sharing (the **separate-before-serializing-shared-state** principle skill). Then message passing, then `std::atomic` with the default `seq_cst`, then a `std::mutex` held through `std::scoped_lock`. Weaker memory orders need a written proof and a TSan run. `std::jthread` over `std::thread`, so a forgotten join can't terminate the process. |
| Headers | Include what you use. Forward-declare in headers to cut rebuilds. No `using namespace` in a header. Anonymous namespace (not `static`) for file-local functions. |
| Casts | No C-style casts. `static_cast` for conversions, `std::bit_cast` for representation, `const_cast` never on an object that was defined `const`. Narrowing conversions use brace-init so the compiler rejects them. |
| Ranges and algorithms | Prefer a named `<algorithm>`/`std::ranges` call to a raw loop when one exists, so the loop's intent has a name. Keep a raw loop when it is the clearer of the two. |
| Sanitizers are the check | Run tests under ASan+UBSan in a debug preset, and TSan for anything concurrent. A clean `-Wall -Wextra -Wpedantic -Werror` build is the floor, not the proof (the **prove-it-works** principle skill). |
| Measure before optimizing | Performance claims go through the **benchmark-checklist** skill. Build Release with symbols for profiling. Never trust a Debug-build timing. |

Examples with the reasoning behind each rule: `references/patterns.md`.
