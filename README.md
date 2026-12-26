# Inrupt release signing keys

Inrupt signs every release of Inrupt Enterprise Solid Server (ESS) software that it distributes through Git. Each release is a Git tag, and each tag carries a signature made with the key in this repository.

## Current key

| | |
| --- | --- |
| Identity | `releases@inrupt.com` |
| Key type | Ed25519 (SSH signature) |
| File | [`inrupt-release-signing-key.pub`](inrupt-release-signing-key.pub) |
| SHA-256 fingerprint | `SHA256:Ov56OjnIOQ41+6SY9CSPvZDgzeIZBgWXqdv8M5B7U7A` |

The reference for this key is <https://www.inrupt.com/security/release-signing-keys>. The address <https://www.inrupt.com/security/inrupt-release-signing-key.pub> serves the file in this repository.

## Check the key before you use it

```bash
ssh-keygen -lf inrupt-release-signing-key.pub
```

The `SHA256:` value it prints must be exactly the fingerprint above and on Inrupt's release signing keys page. If it differs, don't use it, and contact security@inrupt.com.

## Key changes

If Inrupt replaces this key, the new key is published here and on the release signing keys page before it is used, with the date it takes effect. The old key moves to a `retired/` folder, so that older releases can still be checked.

Retired release signing keys: none.

## security.txt and the security team's PGP key

This repository also holds files that www.inrupt.com serves through redirects, because the website can't serve plain-text files itself:

| File | Served at | Purpose |
| --- | --- | --- |
| [`security.txt`](security.txt) | <https://www.inrupt.com/.well-known/security.txt> and <https://www.inrupt.com/security.txt> | How to report a security issue ([RFC 9116](https://www.rfc-editor.org/rfc/rfc9116)) |
| [`inrupt-security-public.asc`](inrupt-security-public.asc) | <https://www.inrupt.com/security/inrupt-security-public.asc> | Current OpenPGP key for encrypting reports to security@inrupt.com |

### Current key

| | |
| --- | --- |
| Identity | Inrupt Security Team (Inrupt Security 2026 Key) `security@inrupt.com` |
| Key type | RSA 4096, with an RSA 4096 encryption subkey |
| Fingerprint | `0E8B B6C1 C4B7 A55B E7FF 18B3 BAE5 5F30 5800 3DB9` |
| Valid | 2026-12-26 to 2028-12-25 |

Check it with:

```bash
gpg --show-keys inrupt-security-public.asc
```

The fingerprint it prints must match the one above and the one on <https://www.inrupt.com/security>. If they differ, don't use the key, and contact security@inrupt.com.

The previous key (fingerprint `A0C4 615E 02AF 85F5 141D 7F77 120A 4899 8DE0 8BDC`) has certified this key. If you already trust the previous key, check the hand-over:

```bash
gpg --import inrupt-security-public.asc retired/inrupt-security-2025-public.asc
gpg --check-sigs 0E8BB6C1C4B7A55BE7FF18B3BAE55F3058003DB9
```

A line starting `sig!` from `120A48998DE08BDC` shows the previous key's certification is valid.

### Previous key

[`retired/inrupt-security-2025-public.asc`](retired/inrupt-security-2025-public.asc) (2025 Key, fingerprint `A0C4 615E 02AF 85F5 141D 7F77 120A 4899 8DE0 8BDC`) stays valid until 2027-04-03. Inrupt can still read messages encrypted to it, but please use the current key for new reports.

### Keeping it current

The `Expires` field in `security.txt` must stay less than a year ahead and must not pass the current key's expiry date. Replace the key at least 90 days before it expires.

## Contact

security@inrupt.com
