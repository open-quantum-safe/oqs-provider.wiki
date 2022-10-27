# Interoperability

## https://datatracker.ietf.org/doc/html/draft-ietf-tls-hybrid-design-00

oqsprovider by default follows the implementation of [oqs-openssl111](https://github.com/open-quantum-safe/openssl) which in turn follows the above RFC draft.

## https://datatracker.ietf.org/doc/draft-ietf-lamps-dilithium-certificates

This more recent RFC draft calls for Dilithium private keys to only optionally contain public key components. Enabling conceptual interoperability with this proposal, a `cmake` build define is available in `oqsprovider` for all QSC algorithms supported:

### NOPUBKEY_IN_PRIVKEY

Setting this `cmake` build variable to "ON" eliminates public key components from PKCS#8 files. A provider binary built with this capability is denoted by the added "-nopub" designation in its version information. This can be displayed for example by running `openssl list -providers -provider oqsprovider`.

