# Oblivion Encryptor

Post-quantum, authenticated, streaming file encryption in one Python file.
It is built only from standardized primitives provided by the `cryptography` package; there are no home-made ciphers.

| Purpose | Primitive |
|---|---|
| Key establishment | ML-KEM-1024 (FIPS 203) **+** X25519, hybrid (both must break) |
| Password hardening | Argon2id (RFC 9106), up to 1 GiB |
| Key derivation | HKDF-SHA3-512 bound to the whole header |
| Bulk encryption | AES-256-GCM, optionally cascaded with ChaCha20-Poly1305 |
| Signatures (optional) | ML-DSA-87 (FIPS 204) |
| Integrity | per-chunk AEAD, key-commitment tag, truncation and reorder protection |

## Install

```bash
pip install -r requirements.txt     # or: pip install .
python oblivion.py selftest         # run the built-in tests
```

Needs Python 3.10+ and a recent `cryptography` with ML-KEM, ML-DSA and Argon2id (tested with 50.0.2).

## Quick start

```bash
oblivion keygen alice                                   # alice.oblivion-pub (share) + alice.oblivion-key (secret)
oblivion fingerprint alice.oblivion-pub                 # compare out of band
