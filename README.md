# interactor-cage-guest

The cage stage as a godot-sandbox guest: the (1,3) biharmonic bind and the in-motion cage fit on L-BFGS-B.

## What it is for

The Lean tree states the cage kernels and emits them as Slang, which compiles for both the CPU and the GPU, so every kernel the guest runs comes from Lean. The guest ELF builds from this repository alone, with what it needs in `vendor/`. RFD66606-2277 owns the design.

## Build and run

The guest ELF builds from this repository and its `vendor/` folder, with the toolchain file of `repository-riscv64-sysroot`:

```sh
cmake -S . -B build -G Ninja -DCMAKE_TOOLCHAIN_FILE=<repository-riscv64-sysroot>/toolchain.cmake
cmake --build build --target cage
```

The Lean kernels:

```sh
cd lean
lake build
```

`kernels/cage/gen.sh` regenerates the kernels from Lean.

## Status

The `lean` workflow builds the Lean kernels. No workflow builds the guest ELF; `CMakeLists.txt` defines it.

## Licence

MIT. See [LICENSE](LICENSE).
