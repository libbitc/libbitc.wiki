## Priority One

- [x] Rebrand picocoin as libbitc
- [ ] Update all tests with latest from Bitcoin Core
- [x] Add script test flags
  - [x] Add SCRIPT_VERIFY_DERSIG test flag
  - [x] Add SCRIPT_VERIFY_LOW_S test flag
  - [x] Add SCRIPT_VERIFY_NULLDUMMY test flag
  - [x] Add SCRIPT_VERIFY_SIGPUSHONLY test flag
  - [x] Add SCRIPT_VERIFY_MINIMALDATA test flag
  - [x] Add SCRIPT_VERIFY_DISCOURAGE_UPGRADABLE_NOPS test flag
  - [x] Add SCRIPT_VERIFY_CLEANSTACK test flag
  - [x] Add SCRIPT_VERIFY_CHECKLOCKTIMEVERIFY test flag
  - [x] Add SCRIPT_VERIFY_CHECKSEQUENCEVERIFY test flag
- [x] Add OP_CHECKLOCKTIMEVERIFY 
- [x] Add OP_CHECKSEQUENCEVERIFY
- [x] Check Signature Encoding
  - [x] Add IsValidSignatureEncoding check
  - [x] Add IsLowDERSignature check
  - [x] Add IsDefinedHashtypeSignature check
- [x] Check PubKey Encoding
  - [x] Add IsCompressedOrUncompressedPubKey check
  - [x] Add IsCanonicalPubKey check
- [x] Add automatically generated script test cases
- [x] Find and delete OP_CODESEPARATOR from scriptCode
- [x] Create separate crypto convenience library (libitccrypto)
- [x] Replace OpenSSL PRNG dependency ([libfortuna](https://github.com/waitman/libfortuna))
- [x] Update tx test cases

## Priority Two
- [ ] Update tests
  - [ ] Add sighash tests
  - [ ] Add more base58 tests
- [x] Create separate wallet convenience library (libitcwallet)
  - [ ] Use logdb for wallet
- [ ] Expand client framework
- [ ] Investigate using LMDB for block database
- [x] Replace libevent dependency ([libev](http://software.schmorp.de/pkg/libev.html))
- [x] Replace libjansson dependency ([cJSON](https://github.com/DaveGamble/cJSON))

## Priority Three
- [ ] Move blkdb_locator out of net.c
- [ ] Add a simple error handling framework
- [ ] Add net tests
- [ ] Add client tests (bitsy, brd etc.)
- [ ] Introduce hashing-only serialization mode in script_eval.c
- [ ] Tidy up includes
- [ ] Move test data into test/data directory
- [x] Add a libbitc.pc file
- [x] Add a Debian package files
- [x] Add a rpm package files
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
- [ ] Add script test flags
  - [ ] Add SCRIPT_VERIFY_WITNESS test flag
  - [ ] Add SCRIPT_VERIFY_DISCOURAGE_UPGRADABLE_WITNESS_PROGRAM test flag

**Checklist: https://en.bitcoin.it/wiki/Protocol_rules**
