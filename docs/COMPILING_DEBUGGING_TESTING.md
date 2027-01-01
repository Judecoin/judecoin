# Compiling, debugging and testing efficiently

This guide covers CMake builds, incremental testing and debugging in Code::Blocks.

See the main README for [build instructions](../README.md#build-instructions) and [dependencies](../README.md#dependencies).

Run the examples from the repository root in a POSIX shell. The `-S` and `-B` options require CMake 3.13 or later. Use a separate build directory for each generator and configuration. In `git submodule status`, a leading `-` marks an uninitialized submodule and `+` indicates a revision mismatch.

## Basic compilation

The top-level [Makefile](../Makefile) provides targets that configure CMake and invoke `make`. Some also run `make test`. The examples below invoke CMake directly with a single-configuration generator.

For a Release build without tests, specify both the source directory and the build directory.

```bash
DIR_SRC="$PWD"
cmake -S "$DIR_SRC" -B build/dev-release -G "Unix Makefiles" \
  -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=OFF
cmake --build build/dev-release --parallel 2
```

`DIR_SRC` points to the Judecoin source tree. A successful build places application binaries in `build/dev-release/bin`. For configuration errors, see the troubleshooting table below.

For a Debug build with tests, review the [functional test prerequisites](../tests/README.md#functional-tests). The [notification test](../tests/unit_tests/notify.cpp) invokes `test_notifier`, a separate executable. Build it alongside `unit_tests` before running the full suite.

```bash
cmake -S . -B build/dev-tests -G "Unix Makefiles" \
  -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTS=ON
cmake --build build/dev-tests --target unit_tests --parallel 2
cmake --build build/dev-tests --target test_notifier --parallel 2
(cd build/dev-tests && ctest -N -R '^unit_tests$')
```

If the build succeeds and the list contains `unit_tests`, run `(cd build/dev-tests && ctest -R '^unit_tests$' --output-on-failure)`. Build the remaining targets before running the other suites. For coverage, see the [Makefile targets](../README.md#coverage).

**Troubleshooting**

| Symptom | What to check |
| --- | --- |
| CMake 4 rejects the minimum policy version in `external/randomx`. | This submodule requests compatibility with CMake versions older than 3.5. Use a compatible CMake 3.x release that supports the commands above. |
| Unknown CMake command `jude_crypto_autodetect` | The [wallet build](../src/crypto/wallet/CMakeLists.txt) calls `jude_crypto_autodetect`. The [pinned dependency](https://github.com/monero-project/supercop/blob/633500ad8c8759995049ccd022107d1fa8a1bbc9/functions.cmake) defines `monero_crypto_autodetect`. |
| GoogleTest source directory missing | The [test build](../tests/CMakeLists.txt) expects `external/gtest`. A system package alone may leave this path empty. |
| Missing `scaling_2026.cpp` | The [unit test target](../tests/unit_tests/CMakeLists.txt) references this name. The tracked [scaling_2021.cpp](../tests/unit_tests/scaling_2021.cpp) contains `fee_2026_scaling` cases. Confirm the intended sources before changing the build list. |
| RPC tests cannot start the daemon. | The [launcher](../tests/functional_tests/functional_tests_rpc.py) looks for `bin/juded`. The [daemon target](../src/daemon/CMakeLists.txt) produces `bin/judecoind`. |

## Use cases

### Test Driven Development (TDD) - shared libraries for release builds

Shared libraries can reduce disk use and relinking time. In a fresh configuration, the project defaults to shared internal libraries for a non-static Debug build. For a Release build with shared libraries and tests, set both options explicitly.

```bash
cmake -S . -B build/tdd -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release \
  -DSTATIC=OFF -DBUILD_SHARED_LIBS=ON -DBUILD_TESTS=ON
cmake --build build/tdd --target unit_tests --parallel 2
cmake --build build/tdd --target test_notifier --parallel 2
(cd build/tdd && ctest -N -R '^unit_tests$')
```

Once the entry is listed, run `(cd build/tdd && ctest -R '^unit_tests$' --output-on-failure)` after each rebuild.

Start with a test that describes the desired behavior and confirm why it fails. Change the implementation, rebuild the affected target and run the selected test again. With the implementation in a `.cpp` file, an incremental build can reuse unchanged test objects. Changes to headers or interfaces may require recompilation or relinking. Run the related suite after the individual test passes.

### Project generation for IDEs

CMake can generate project files for many IDEs. List the generators available in the installed version with the following command.

```bash
cmake --help
```

CMake [deprecated the CodeBlocks extra generator](https://cmake.org/cmake/help/latest/generator/CodeBlocks.html) in 3.27. If the generator is unavailable, open the source tree in an IDE with CMake support and select the `unit_tests` target from the Debug configuration above.

Where available, use the generator name `CodeBlocks - Unix Makefiles` to produce Makefiles and a `.cbp` project file.

### Debugging in Code::Blocks (CB)

For installations that list the generator, prepare a separate Debug build with two parallel jobs.

```bash
cmake -S . -B build/codeblocks -G "CodeBlocks - Unix Makefiles" \
  -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTS=ON
cmake --build build/codeblocks --target unit_tests --parallel 2
cmake --build build/codeblocks --target test_notifier --parallel 2
```

After a successful build, open the generated project file, normally `jude.cbp`, in CB. Select the target to debug from the menu bar.

```text
Build -> Select target -> unit_tests
```

Use GoogleTest filters to narrow the scope of a debugging session. From the repository root, list the test cases in the executable.

```bash
./build/codeblocks/tests/unit_tests/unit_tests --gtest_list_tests
```

If the list includes the `logging.` suite, run its tests with the following filter.

```bash
./build/codeblocks/tests/unit_tests/unit_tests --gtest_filter="logging.*"
```

This parameter is what we need to transfer to CB in order to reflect the same behavior in the CB debugger. From the main menu, select:

```text
Project -> Set program's arguments...
```

In the `Program's arguments` textbox, enter the filter.

```text
--gtest_filter="logging.*"
```

Press `F9` or select the following menu item and confirm that the expected tests run.

```text
Build -> Build and run
```

Set your breakpoints and start the debugger.

```text
Debug -> Start/Continue
```
