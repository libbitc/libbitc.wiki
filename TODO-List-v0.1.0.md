## Priority One
- [x] Update all tests with latest from Bitcoin Core
- [x] Implement SegWit
- [x] Add script test flags
  - [x] Add SCRIPT_VERIFY_WITNESS test flag
  - [x] Add SCRIPT_VERIFY_DISCOURAGE_UPGRADABLE_WITNESS_PROGRAM test flag
  - [x] Add SCRIPT_VERIFY_MINIMALIF test flag
  - [x] Add SCRIPT_VERIFY_NULLFAIL test flag
  - [x] Add SCRIPT_VERIFY_WITNESS_PUBKEYTYPE test flag

## Priority Two
- [ ] Fix up network protocol versioning (version.h)
- [x] Create separate wallet convenience library (libitcwallet)
  - [ ] Use logdb for wallet
- [ ] Expand client framework
- [ ] Use LMDB for block database
- [ ] Wallet passphrase via file descriptor not environment variable

## Priority Three
- [x] Remove unused nHashType from function parameter lists
- [ ] Tidy up script_names.c
- [x] Update checkpoints.c
- [ ] Move blkdb_locator out of net.c
- [ ] Add a simple error handling framework
- [ ] Add net tests
- [ ] Add client tests (bitsy, brd etc.)
- [ ] Introduce hashing-only serialization mode in script_eval.c
- [ ] Tidy up includes
- [ ] block sigops total, not just count them.
- [ ] difficulty.
- [ ] subsidy.
- [ ] median time.
- [ ] reorg.
- [ ] TX_SCRIPTHASH
- [ ] TX_MULTISIG
- [ ] peerman: fix bn_group()

## Other
- [ ] Investigate if libbase58 is faster or more efficient

**Checklist: https://en.bitcoin.it/wiki/Protocol_rules**
