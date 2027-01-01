# Running all tests

Use an isolated checkout with disposable wallets and node data. See the [build instructions](../README.md#build-instructions) and [developer guide](../docs/COMPILING_DEBUGGING_TESTING.md) for dependencies and configuration.

Run the examples from the repository root. Install the [functional test dependencies](#functional-tests) before configuring. This command builds the Debug tests with two parallel jobs and runs the tests selected by `debug-test`.

```bash
make -j2 USE_SINGLE_BUILDDIR=1 debug-test
```

| Make target | Build | Tests after a successful build |
| --- | --- | --- |
| `make` or `make release-all` | Release with tests | Does not run the tests. |
| `make debug-test` | Debug with tests | Runs CTest with `libwallet_api_tests` excluded. |
| `make release-test` | Release with tests | Runs the registered tests. |
| `make coverage` | Debug with tests and coverage instrumentation on supported toolchains | Runs the tests. Generate the coverage report separately. |

To test a release build, replace `debug-test` with `release-test` in the previous command.

`USE_SINGLE_BUILDDIR=1` selects `build/debug` or `build/release`. Without this setting, a normal Git checkout uses `build/<system>/<branch-or-revision>/<configuration>`. Keep different configurations in separate directories, especially Debug and coverage builds, which share the Debug path in the [Makefile](../Makefile).

In the build directory, `ctest -N` lists registered tests without running them. Check the selected names and report skipped, excluded and failed tests separately. A filter matching zero tests does not establish a pass.

After building all targets, run `ctest --output-on-failure` from the build directory to run the full suite. Unlike `make debug-test`, this includes [wallet API tests](libwallet_api_tests/scripts/README.md) when registered.

# Core tests

Core tests can take several hours because they validate many combinations of blocks and transactions.

Tests are located in `tests/core_tests/`, and follow a straightforward naming convention. Most cases cover core functionality (`block_reward.cpp`, `chaingen.cpp`, `rct.cpp`, etc.), while some cover basic security tests (`double_spend.cpp` & `integer_overflow.cpp`).

To run only Judecoin's core tests after building, use the following commands.

```bash
(
  cd build/debug/tests/core_tests || exit 1
  ctest -N
  ctest --output-on-failure
)
```

To run the same tests on a release build, replace `debug` with `release`.

# Crypto Tests

Crypto tests are located under the `tests/crypto` directory.

- `crypto-tests.h` declares the test harness interfaces.
- `main.cpp` implements the driver for the crypto tests.

Tests correspond to components under `src/crypto/`. Follow the existing naming convention when adding tests. The registered test names include `cncrypto` and `cnv4-jit`.

```bash
(
  cd build/debug/tests/crypto || exit 1
  ctest -N
  ctest --output-on-failure
)
```

To run the same tests on a release build, replace `debug` with `release`.

# Functional tests

Functional tests are located under the `tests/functional_tests` directory.

Before configuring a test build, install the Python modules in a dedicated environment. The `pyzmq` distribution provides the `zmq` module.

```bash
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install requests psutil monotonic pyzmq deepdiff
python3 -c "import requests, psutil, monotonic, zmq, deepdiff"
```

Check that CMake selects this interpreter. The [functional test configuration](functional_tests/CMakeLists.txt) checks these imports before registering `functional_tests_rpc` and `check_missing_rpc_methods`. Missing modules can cause both tests to be skipped. Set `-DEXPECT_FUNCTIONAL_TESTS=ON` at configuration time if missing imports should stop the build. Reconfigure after changing the environment.

The [RPC test driver](functional_tests/functional_tests_rpc.py) starts several daemons and wallet RPC processes. It looks for `bin/juded`, while the [daemon target](../src/daemon/CMakeLists.txt) produces `bin/judecoind`. Without a matching executable, the launcher cannot start the daemons. Wallets and logs are under `functional-tests-directory` and `tests/functional_tests` in the build directory, respectively.

For a manual check, start a single offline regression-test node with a fresh data directory and fixed difficulty. Stop it before starting the automated suite.

```bash
./build/debug/bin/judecoind --regtest --offline --fixed-difficulty 1 \
  --data-dir ./build/debug/regtest-data
```

For manual multi-node tests, assign distinct data directories and ports, use the same fixed difficulty and select local peers with `--add-exclusive-node`. The automated launcher manages connections and sets the Python environment. Its default selection includes `blockchain.py` and omits `speed.py`.

## Parameters

The RPC test launcher passes these environment variables to the test processes.

### Mining test

Judecoin used RandomJDX for proof of work. The mainnet switched to [Pulse proof of stake](https://www.judecoin.info/consensus-evolution) at block 882,300 (protocol v17). The options below control local regression tests.

- `MINING_NO_MEASUREMENT` selects fixed timeouts when present. Unset it to restore measurement.
- `MINING_SILENT` suppresses mining logs when set to a value other than `0`. The launcher defaults to `1` if unset.

To run the RPC suite with fixed timeouts and verbose output, use the following command. Logs may include test wallet data.

```bash
(
  cd build/debug || exit 1
  ctest -N -R '^functional_tests_rpc$'
  MINING_NO_MEASUREMENT=1 ctest -V -R '^functional_tests_rpc$'
)
```

# Fuzz tests

The `tests/fuzz` directory contains the fuzz tests. The [AFL helper](../contrib/fuzz_testing/fuzz.sh) requires American Fuzzy Lop and a compatible build environment. See the [RPC test harness documentation](fuzz/fuzz_rpc/README.md) for the local test layout.

## OSS-Fuzz

[OSS-Fuzz](https://github.com/google/oss-fuzz) maintains project configurations separately. The examples below show historical output for the project name `jude`.

### Build and run fuzzers by way of OSS-Fuzz

<details>
<summary>Historical OSS-Fuzz examples</summary>

**Building Judecoin's fuzzers with OSS-Fuzz**

```text
$ git clone https://github.com/google/oss-fuzz
$ cd oss-fuzz
$ python3 infra/helper.py build_fuzzers jude

# Historical build output
$ ls build/out/jude/
base58_fuzz_tests                       cold-outputs_fuzz_tests_seed_corpus.zip      llvm-symbolizer                              signature_fuzz_tests
base58_fuzz_tests_seed_corpus.zip       cold-transaction_fuzz_tests                  load-from-binary_fuzz_tests                  signature_fuzz_tests_seed_corpus.zip
block_fuzz_tests                        cold-transaction_fuzz_tests_seed_corpus.zip  load-from-binary_fuzz_tests_seed_corpus.zip  transaction_fuzz_tests
block_fuzz_tests_seed_corpus.zip        http-client_fuzz_tests                       load-from-json_fuzz_tests                    transaction_fuzz_tests_seed_corpus.zip
bulletproof_fuzz_tests                  http-client_fuzz_tests_seed_corpus.zip       load-from-json_fuzz_tests_seed_corpus.zip    tx-extra_fuzz_tests
bulletproof_fuzz_tests_seed_corpus.zip  levin_fuzz_tests                             parse-url_fuzz_tests                         tx-extra_fuzz_tests_seed_corpus.zip
cold-outputs_fuzz_tests                 levin_fuzz_tests_seed_corpus.zip             parse-url_fuzz_tests_seed_corpus.zip
```

**Run fuzzing harness with OSS-Fuzz**

The following excerpt starts in the OSS-Fuzz root directory after a successful build.

```text
$ python3 infra/helper.py run_fuzzer jude base58_fuzz_tests
...
...
INFO: Loaded 1 modules   (9075 inline 8-bit counters): 9075 [0x55d1c3d6cfd8, 0x55d1c3d6f34b),
INFO: Loaded 1 PC tables (9075 PCs): 9075 [0x55d1c3d6f350,0x55d1c3d92a80),
INFO:        1 files found in /tmp/base58_fuzz_tests_corpus
INFO: -max_len is not provided; libFuzzer will not generate inputs larger than 4096 bytes
INFO: seed corpus: files: 1 min: 95b max: 95b total: 95b rss: 33Mb
#2      INITED cov: 18 ft: 19 corp: 1/95b exec/s: 0 rss: 33Mb
#3      NEW    cov: 19 ft: 23 corp: 2/190b lim: 95 exec/s: 0 rss: 34Mb L: 95/95 MS: 1 ChangeByte-
#4      NEW    cov: 20 ft: 24 corp: 3/285b lim: 95 exec/s: 0 rss: 34Mb L: 95/95 MS: 1 ChangeByte-
#5      NEW    cov: 22 ft: 26 corp: 4/359b lim: 95 exec/s: 0 rss: 34Mb L: 74/95 MS: 1 EraseBytes-
#6      NEW    cov: 23 ft: 29 corp: 5/454b lim: 95 exec/s: 0 rss: 34Mb L: 95/95 MS: 1 ChangeByte-
#8      NEW    cov: 24 ft: 30 corp: 6/549b lim: 95 exec/s: 0 rss: 34Mb L: 95/95 MS: 2 CrossOver-ChangeBit-
#12     NEW    cov: 25 ft: 35 corp: 7/606b lim: 95 exec/s: 0 rss: 34Mb L: 57/95 MS: 4 ChangeBinInt-ShuffleBytes-ShuffleBytes-EraseBytes-
#14     NEW    cov: 26 ft: 38 corp: 8/655b lim: 95 exec/s: 0 rss: 34Mb L: 49/95 MS: 2 ChangeBinInt-EraseBytes-
#17     NEW    cov: 27 ft: 40 corp: 9/708b lim: 95 exec/s: 0 rss: 34Mb L: 53/95 MS: 3 ChangeASCIIInt-ChangeBit-EraseBytes-
#18     NEW    cov: 28 ft: 41 corp: 10/803b lim: 95 exec/s: 0 rss: 34Mb L: 95/95 MS: 1 ChangeByte-
#20     NEW    cov: 28 ft: 42 corp: 11/852b lim: 95 exec/s: 0 rss: 34Mb L: 49/95 MS: 2 ChangeASCIIInt-ShuffleBytes-
#22     REDUCE cov: 28 ft: 42 corp: 11/847b lim: 95 exec/s: 0 rss: 34Mb L: 90/95 MS: 2 ChangeBinInt-CrossOver-
#25     NEW    cov: 29 ft: 47 corp: 12/942b lim: 95 exec/s: 0 rss: 34Mb L: 95/95 MS: 3 ChangeBit-ChangeBit-CopyPart-
#39     REDUCE cov: 29 ft: 47 corp: 12/941b lim: 95 exec/s: 0 rss: 34Mb L: 94/95 MS: 4 ChangeByte-CopyPart-ChangeASCIIInt-EraseBytes-
#41     NEW    cov: 30 ft: 48 corp: 13/991b lim: 95 exec/s: 0 rss: 34Mb L: 50/95 MS: 2 CopyPart-CrossOver-
#57     NEW    cov: 31 ft: 49 corp: 14/1068b lim: 95 exec/s: 0 rss: 34Mb L: 77/95 MS: 1 InsertRepeatedBytes-
#63     NEW    cov: 32 ft: 50 corp: 15/1147b lim: 95 exec/s: 0 rss: 34Mb L: 79/95 MS: 1 CrossOver-
...
```

</details>

# Hash tests

Hash tests under `tests/hash` use text files containing reference values. To run only the tests in this directory after building, use the following commands.

```bash
(
  cd build/debug/tests/hash || exit 1
  ctest -N
  ctest --output-on-failure
)
```

To run the same tests on a release build, replace `debug` with `release`.

Use the `-R` option to run a specific hash test. For example, to run only `blake2b`, use the registered name `hash-blake2b`.

```bash
(cd build/debug && ctest -R '^hash-blake2b$' --output-on-failure)
```

# Libwallet API tests

The [test configuration](CMakeLists.txt) includes `libwallet_api_tests` when `BUILD_TESTS` and `BUILD_GUI_DEPS` are enabled. Review the [wallet fixtures and network settings](libwallet_api_tests/scripts/README.md) before running the suite. The Debug Makefile test target excludes it.

# Net Load tests

The [network load test definitions](net_load_tests/CMakeLists.txt) build `net_load_tests_srv` and `net_load_tests_clt` as separate programs. They have no CTest entries in that file. Check the listening addresses and ports before using them on a private test network.

# Performance tests

Performance tests are located in `tests/performance_tests` and measure performance on the host machine.

To run only Judecoin's performance tests after building, use the following commands.

```bash
(
  cd build/debug/tests/performance_tests || exit 1
  ./performance_tests
)
```

If the executable is missing, check that the build was configured with `-DBUILD_TESTS=ON`. To build this target alone, run `cmake --build build/debug --target performance_tests` from the repository root. Record the build type and machine configuration when comparing results.

To run the same tests on a release build, replace `debug` with `release`.

# Unit tests

Unit tests are defined under the `tests/unit_tests` directory. Independent components are tested individually to ensure they work properly on their own.

The [notification test](unit_tests/notify.cpp) runs `test_notifier` from the same directory as `unit_tests`. If you build individual targets, build both before running the full unit test suite.

```bash
(
  cd build/debug/tests/unit_tests || exit 1
  ctest -N
  ctest --output-on-failure
)
```

To run the same tests on a release build, replace `debug` with `release`.

# Writing new tests

## Test hygiene

When writing new tests, implement functions in `.cpp` or `.c` files and keep declarations in `.h` files where possible. Follow the conventions of the surrounding suite.

## Writing fuzz tests

Document the input format, expected behavior and dependencies of each local test. Keep test data synthetic and reproducible. Follow the [private reporting guidance](../README.md#vulnerability-response) for sensitive findings.
