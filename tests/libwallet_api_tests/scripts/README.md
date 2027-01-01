# Running libwallet_api tests

## Environment for the tests

Use disposable wallets and isolated daemon endpoints. The suite creates, moves and deletes wallet files and can initiate transfers.

* Configure a separate build with `BUILD_TESTS=ON` and `BUILD_GUI_DEPS=ON`. Check the [test selection](../../CMakeLists.txt) and [wallet API target](../CMakeLists.txt). The `debug-test` Makefile target explicitly excludes this suite.
* Match the wallet network to the daemon network and RPC listener.
* Prepare a writable directory for the six test wallets, `wallet_01.bin` through `wallet_06.bin`, and their associated files. Individual tests may use only a subset.

The [test program](../main.cpp) reads these settings at startup.

| Variable | Default | Purpose |
| --- | --- | --- |
| `TESTNET_DAEMON_ADDRESS` | `localhost:38081` | Daemon endpoint used by testnet cases. |
| `MAINNET_DAEMON_ADDRESS` | `localhost:18081` | Test endpoint for cases using the mainnet network type. |
| `WALLETS_ROOT_DIR` | `/var/jude/testnet_pvt` | Directory containing the pre-generated test wallets. |

Set `WALLETS_ROOT_DIR` to an absolute path. CTest runs the program from its build subdirectory, and some cases create temporary files outside the wallet directory.

| Network | Default RPC port in the [source tree](../../../src/cryptonote_config.h) | Wallet API test defaults |
| --- | --- | --- |
| Mainnet | `16063` | `MAINNET_DAEMON_ADDRESS` uses `localhost:18081`. |
| Testnet | `28081` | `TESTNET_DAEMON_ADDRESS` uses `localhost:38081`. |
| Stagenet | `38081` | No separate stagenet endpoint is defined by the test program. |

The testnet fixture uses the same port number as the stagenet default. Set the address to match your test daemon. Changing the port alone does not change the wallet network.

From the repository root, configure and build the target, then list its CTest entry without running the tests. See the [build guide](../../../docs/COMPILING_DEBUGGING_TESTING.md) for prerequisites.

```bash
cmake -S . -B build/wallet-tests -G "Unix Makefiles" \
  -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTS=ON -DBUILD_GUI_DEPS=ON
cmake --build build/wallet-tests --target libwallet_api_tests
(cd build/wallet-tests && ctest -N -R '^libwallet_api_tests$')
```

## Generating test wallets

The scripts pass `--testnet`, `--trusted-daemon` and `localhost:38081` directly to the CLI. Use a daemon you control. The environment variables above affect the test program only.

* [create_wallets.sh](create_wallets.sh) creates six wallets with empty passwords in the current directory. Run it in an empty directory and set `WALLETS_ROOT_DIR` to that location. The optional `wallet_m` creation line is commented out.
* [mining_start.sh](mining_start.sh) and [mining_stop.sh](mining_stop.sh) use `rlwrap` and `judecoin-wallet-cli` to start and stop mining for `wallet_m` on private test networks that support mining.
* [send_funds.sh](send_funds.sh) reads the six `.address.txt` files and attempts seven rounds of transfers from `wallet_m`. Check every destination, the amounts and the network before use. Skip funding for cases that do not require a balance.

With the wallets and both test endpoints ready, run the suite from the repository root.

```bash
(cd build/wallet-tests && ctest -R '^libwallet_api_tests$' --output-on-failure)
```

Check the test count and remove wallet data and identifying paths from any logs you share.
