# Security

## Verifying downloads

Every release has a `SHA256SUMS` and a detached signature `SHA256SUMS.asc`, made with the GPG key published at
`https://github.com/macskas.gpg`:

```
Fingerprint: CE35 1C57 7ECC 8B69 73CB  C2F6 5BFC 100B 03F6 0A3F
```

Do not install anything whose signature does not verify against this fingerprint.

## Reporting a problem

Report problems in these packages through GitHub's private vulnerability reporting (Security → Report a
vulnerability), not in a public issue. Bugs in glibc itself belong upstream (https://sourceware.org/glibc/);
tell us too if a fix should be carried into these builds.
