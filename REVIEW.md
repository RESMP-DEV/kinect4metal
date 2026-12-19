<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/kinect4metal

## What matters

- Review RESMP-DEV/kinect4metal as the source of truth for the macOS-native Kinect v2 driver with Metal compute.
- Prefer Metal and VideoToolbox paths over legacy compatibility layers and preserve clean C++ interfaces for eventual Swift bridging.
- For C/C++ changes, check bounds and integer overflow, ownership and lifetime, alignment, thread safety, error propagation, compiler guards, and ABI/API compatibility.

## Blocking

- A change to device IO, decoding, depth processing, or the Metal path that does not build the affected target and run the relevant validation or example script.
- A change to a public header or core interface that breaks its supported callers without migrating them in the same pull request.

## Accepted

- The macOS-only posture is deliberate; do not flag the absence of portability scaffolding.

## Severity calibration

- **critical:** Data loss, a credential or private data leaking, a guard bypassed.
- **high:** A contract the repository depends on is broken.
- **medium:** A real gap that does not break the contract: a missing test, a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- `cmake -S . -B build -G Xcode` and `cmake --build build --config Release` pass on the change, with exit codes in the PR body.
- `validate_metal_impl.sh` passes when the change touches the Metal path.
