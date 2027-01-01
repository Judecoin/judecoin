# Judecoin hard fork release checklist

Record the network, version, platforms, reviewer and date for each release. Check off verified items and link the evidence. Note any failures, skipped checks or inapplicable items and the reasons.

| Change | Checks to apply |
| --- | --- |
| Documentation only | Check accuracy, links, examples, rendering, privacy and the final diff. No software release steps are required. |
| Software update | Review source, regression tests, packages, recovery and notifications. A maintenance release such as the [v4.1.0 shared-node voting fix](https://github.com/Judecoin/judecoin/releases/tag/v4.1.0) does not by itself require a new fork height. |
| Protocol upgrade | Also verify activation, compatibility, consensus behavior and operator readiness for each affected network. |

- [ ] Security audit
- [ ] Code audit
- [ ] Record the affected components, required upgrades, supported versions and known limitations.
- [ ] Verify database compatibility, backup restoration and rollback limits, including restrictions after activation.

**Hardware wallets**

Apply each device checklist only when the integration is affected. Record the firmware, application and host software versions actually tested.

- [ ] Ledger integration
  - [ ] Ledger notified
  - [ ] Pull request made against the Judecoin codebase, if needed
  - [ ] Pull request merged into the Judecoin codebase, if needed
  - [ ] Ledger app integration coded
  - [ ] Ledger Judecoin app update available

- [ ] Trezor integration
  - [ ] Trezor notified
  - [ ] Pull request made against the Judecoin codebase, if needed
  - [ ] Pull request merged into the Judecoin codebase, if needed
  - [ ] Trezor firmware update coded
  - [ ] Trezor firmware update available

**Activation and notifications**

- [ ] Fork height set for each network undergoing a protocol upgrade
  - [ ] Confirm the activation height `H`, old and new protocol versions, required software and estimated activation time in UTC.
  - [ ] Publish the schedule on the community website.
  - [ ] Update the community news with operator instructions.
  - [ ] Social media announcement, if applicable

- [ ] Notify wallets
  - [ ] Judecoin wallet users
  - [ ] Supported third-party wallet providers, if applicable
  - [ ] Hardware wallet providers, if applicable
  - [ ] Ecosystem wallet partners, if applicable

- [ ] Notify exchanges and service providers
  - [ ] Supported exchanges, if applicable
  - [ ] Supported swap or liquidity providers, if applicable
  - [ ] Supported payment processors, if applicable
  - [ ] Other ecosystem service providers, if applicable

- [ ] Notify Service Node operators of the upgrade window, compatibility requirements and recovery procedure.
- [ ] For networks with proof-of-work mining, notify mining pools.
  - [ ] Supported mining pools, if applicable
  - [ ] Mining pool operators, if applicable

**Release branch and source**

- [ ] Identify the release branch or revision and record the exact tag, commit and submodule revisions.
  - [ ] Update `src/version.cpp.in` with the new version and new release name, if necessary
  - [ ] Compare the tagged version template, build inputs and version reported by each binary. Document missing inputs or discrepancies.
  - [ ] Update the [software upgrade table](../README.md#scheduled-software-upgrades) for a protocol change or update the recommended software version for a maintenance release.
  - [ ] Review [build instructions](COMPILING_DEBUGGING_TESTING.md), dependency versions, platform requirements and release notes.

- [ ] Review checkpoint changes if the release requires them.
  - [ ] Verify the target network, height and block hash independently before changing `src/checkpoints/checkpoints.cpp`.
  - [ ] If regenerating `src/blocks/checkpoints.dat`, use a compatible export tool and a verified offline database copy in a clean staging directory.
  - [ ] Check the exported file and its SHA-256 digest before updating `expected_block_hashes_hash` in `src/cryptonote_core/blockchain.cpp`. Verify loading and synchronization in isolation.

For a mainnet checkpoint export, use a clean directory containing the export tool. Set `DATA_COPY` to the absolute path of the offline data directory containing `lmdb`. Set `COPY_TIP` to the verified last block height in the copy and `HEIGHT` to the last height to include. Use decimal block heights without leading zeros.

The [exporter](../src/blockchain_utilities/blocksdat_file.cpp) uses the tip for a zero or out-of-range stop height and overwrites an existing output file. It writes complete groups of `HASH_OF_HASHES_STEP` blocks (currently 512). The example selects the last block of a group and requires a new output file.

```bash
(
  set -eu
  case "$DATA_COPY" in /*) ;; *) exit 1 ;; esac
  test -f "$DATA_COPY/lmdb/data.mdb"
  test ! -e ./checkpoints.dat
  test ! -L ./checkpoints.dat
  for value in "$HEIGHT" "$COPY_TIP"; do
    case "$value" in ''|0*|*[!0-9]*) exit 1 ;; esac
  done
  test "$HEIGHT" -le "$COPY_TIP"
  test "$((HEIGHT % 512))" -eq 511
  ./jude-blockchain-export --data-dir "$DATA_COPY" \
    --output-file ./checkpoints.dat \
    --block-stop "$HEIGHT" --blocksdat
)
```

Confirm the reported stop height before reviewing the exported file and its digest.

**Network testing and verification**

- [ ] Confirm testnet activation if the upgrade includes a testnet fork.
- [ ] Testnet testing and verification
  - [ ] Ledger testing
  - [ ] Trezor testing
  - [ ] Release-specific testing
  - [ ] RPC testing
  - [ ] RPC documentation reviewed and updated, if needed

- [ ] Confirm stagenet activation if the upgrade includes a stagenet fork.
- [ ] Stagenet testing and verification
  - [ ] Ledger testing
  - [ ] Trezor testing
  - [ ] Release-specific testing

- [ ] Record the [test suites](../tests/README.md) actually run, including failures, skips and exclusions, for each platform.
- [ ] For protocol changes, test `H-1`, `H` and `H+1` in isolation. Check block acceptance and rejection, peer compatibility in both directions, chain tip agreement and reorganization handling.
- [ ] For Pulse or Service Node changes, verify block proposals, validation, signatures, voting, rewards and recovery after restart where applicable.
- [ ] For a shared-node voting fix, reproduce the original case on the affected version and confirm the outcome on the candidate build. Include a control case for an unaffected node.

**Builds and distribution**

- [ ] Record build tools, platform, architecture and exact inputs. Compare independent builds before marking the CLI build reproducible.
- [ ] Verify filenames, archive contents, file sizes and SHA-256 digests. Verify any release signatures against independently confirmed publisher keys. Record unavailable checks.
- [ ] Test extraction, startup and version reporting on each supported platform with fresh data directories.

Apply the following steps to the products and distribution channels used for this release.

- [ ] CLI released
  - [ ] Downloads page updated
  - [ ] `hashes.txt` updated on the website
  - [ ] `downloads.yml` updated on the website
  - [ ] Auto-update DNS records updated, if applicable
  - [ ] Redirects updated on the downloads server, if applicable
  - [ ] Seed nodes updated, if applicable

- [ ] GUI released
  - [ ] Downloads page updated
  - [ ] `hashes.txt` updated on the website
  - [ ] `hashes.txt.sig` updated on the website
  - [ ] `downloads.yml` updated on the website
  - [ ] Auto-update DNS records updated, if applicable
  - [ ] Redirects updated on the downloads server, if applicable

- [ ] Release announcements and follow-up
  - [ ] Publish the release notes and community channel notice.
  - [ ] Update the community website and news feed.
  - [ ] Confirm that public downloads match the approved artifacts.
  - [ ] Post on social media, if applicable.
  - [ ] Check network health, operator reports and recovery readiness after the upgrade.
