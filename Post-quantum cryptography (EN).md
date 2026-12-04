[🇩🇪 DE](Post-Quanten-Kryptographie%20(DE).md)

TL;DR:
- **ML-KEM ([FIPS 203](https://csrc.nist.gov/pubs/fips/203/final))** for encryption / key exchange (e.g., email contents, SSH & TLS connections)
	- common: `mlkem768x25519-sha256` (SSH) or `ML-KEM-768+X25519` (OpenPGP)
- **ML-DSA ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final))** for regular signatures (e.g., email senders, Git commits)
    - common: `ML-DSA-65+Ed25519`
- **SLH-DSA ([FIPS 205](https://csrc.nist.gov/pubs/fips/205/final))** for long-term signatures (e.g., firmware signatures, root certificates)
    - common: `SLH-DSA-SHA2-128s` (or `SLH-DSA-SHAKE-128s`)

Source: https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards
