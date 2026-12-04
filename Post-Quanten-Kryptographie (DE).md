[🇺🇸 EN](Post-quantum%20cryptography%20(EN).md)

TL;DR:
- **ML-KEM ([FIPS 203](https://csrc.nist.gov/pubs/fips/203/final))** für Verschlüsselung / Schlüsselaustausch (z. B. E-Mail-Inhalte, SSH- & TLS-Verbindungen)
	- üblich: `mlkem768x25519-sha256` (SSH) bzw. `ML-KEM-768+X25519` (OpenPGP)
- **ML-DSA ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final))** für reguläre Signaturen (z. B. E-Mail-Absender, Git-Commits)
    - üblich: `ML-DSA-65+Ed25519`
- **SLH-DSA ([FIPS 205](https://csrc.nist.gov/pubs/fips/205/final))** für langfristige Signaturen (z. B. Firmware-Signaturen, Root-Zertifikate)
    - üblich: `SLH-DSA-SHA2-128s` (bzw. `SLH-DSA-SHAKE-128s`)

Quelle: https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards
