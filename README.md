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

Retired keys: none.

## security.txt and the security team's PGP key

This repository also holds two files that www.inrupt.com serves through redirects, because the website can't serve plain-text files itself:

| File | Served at | Purpose |
| --- | --- | --- |
| [`security.txt`](security.txt) | <https://www.inrupt.com/.well-known/security.txt> and <https://www.inrupt.com/security.txt> | How to report a security issue ([RFC 9116](https://www.rfc-editor.org/rfc/rfc9116)) |
| [`inrupt-security-public.asc`](inrupt-security-public.asc) | <https://www.inrupt.com/security/inrupt-security-public.asc> | OpenPGP key for encrypting reports to security@inrupt.com |

The PGP key's fingerprint is `A0C4 615E 02AF 85F5 141D 7F77 120A 4899 8DE0 8BDC`. Check it with:

```bash
gpg --show-keys inrupt-security-public.asc
```

The `Expires` field in `security.txt` must stay less than a year ahead and must not pass the PGP key's own expiry date. Update both before either runs out.

## Contact

security@inrupt.com
