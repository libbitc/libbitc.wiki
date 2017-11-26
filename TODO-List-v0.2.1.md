## Priority One
- [x] Fix up network protocol versioning (version.h)
- [x] Tidy up script_names.c
- [x] Fix defects in db.c highlighted by Coverity
- [ ] Update all tests with latest from Bitcoin Core

## Priority Two
- [x] Create separate wallet convenience library (libitcwallet)
  - [ ] Use logdb for wallet
- [ ] Expand client framework
- [ ] Wallet passphrase via file descriptor not environment variable

## Priority Three
- [ ] Implement BIP173 addresses and tests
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
