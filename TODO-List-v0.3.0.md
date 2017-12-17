## Priority One
- [ ] Re-organize code
  - [x] Separate block and tx code into a primitives subdirectory
  - [x] Move script code into a script subdirectory
- [ ] Update network version
- [ ] Update all tests with latest from Bitcoin Core

## Priority Two
- [ ] Re-organize code
  - [ ] Move lib/message.c into net library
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
 