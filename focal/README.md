# Ubuntu 20.04 (focal): glibc 2.31-0ubuntu9.18+local1

Base: Ubuntu's last public glibc for focal, `2.31-0ubuntu9.18` (`apt-get source glibc=2.31-0ubuntu9.18`, checksums in
[`SHA256SUMS.src`](SHA256SUMS.src)). Everything in it is left as it is; the 34 patches below are added
after Ubuntu's own series, in the order of [`series`](series).

Each patch keeps the header of where it came from, plus `Origin:` and `Last-Update:` lines. "Adapted" means the
code had to be changed to fit this glibc version; the patch's `Note:` line says how.

| Patch | Fixes | Origin | Adapted |
|---|---|---|---|
| `CVE-2026-100290.patch` | CVE-2026-100290 | [Ubuntu glibc 2.35-0ubuntu3.19 (USN-9730-1), debian/patches/CVE-2026-100290.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `CVE-2026-115819.patch` | CVE-2026-115819 | [Ubuntu glibc 2.35-0ubuntu3.19 (USN-9730-1), debian/patches/CVE-2026-115819.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `CVE-2026-121758.patch` | CVE-2026-121758 | [Ubuntu glibc 2.35-0ubuntu3.19 (USN-9730-1), debian/patches/CVE-2026-121758.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `CVE-2026-124024.patch` | CVE-2026-124024 | [Ubuntu glibc 2.35-0ubuntu3.19 (USN-9730-1), debian/patches/CVE-2026-124024.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `CVE-2026-126765.patch` | CVE-2026-126765 | [Ubuntu glibc 2.35-0ubuntu3.19 (USN-9730-1), debian/patches/CVE-2026-126765.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `CVE-2026-136270.patch` | CVE-2026-136270 | [Ubuntu glibc 2.35-0ubuntu3.19 (USN-9730-1), debian/patches/CVE-2026-136270-2.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z01-CVE-2025-15281.patch` | CVE-2025-15281 | [upstream release/2.31/master commit 28eb5caf89 (via Debian bullseye ELTS glibc 2.31-13+deb11u14 git-updates.diff)](https://sourceware.org/git/?p=glibc.git;a=commit;h=28eb5caf89) | yes |
| `z02-CVE-2025-8058.patch` | CVE-2025-8058 | [backport](https://sourceware.org/git/?p=glibc.git;a=commit;h=6fa61e5997cca8c92e7ea9816341ecb63f8623e3) | yes |
| `z03-CVE-2026-0861.patch` | CVE-2026-0861 | [upstream release/2.31/master commit f18446d7b4 (via Debian bullseye ELTS glibc 2.31-13+deb11u14 git-updates.diff)](https://sourceware.org/git/?p=glibc.git;a=commit;h=f18446d7b4) | yes |
| `z04-CVE-2026-0915.patch` | CVE-2026-0915 | [upstream](https://sourceware.org/git/?p=glibc.git;a=commit;h=1bc1832cfc74c2a601220969f36e789a5e9f0ebe) | yes |
| `z05-CVE-2026-4046.patch` | CVE-2026-4046 | [upstream](https://sourceware.org/git/?p=glibc.git;a=commit;h=7abd383d439dc348419a9fd526d42ea4591e8aaf) | yes |
| `z06-CVE-2026-5450.patch` | CVE-2026-5450 | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-5450.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z07-CVE-2026-5928.patch` | CVE-2026-5928 | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-5928.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z08-CVE-2026-6238-pre1.patch` | CVE-2026-6238 (prerequisite 1) | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-6238-pre1.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z09-CVE-2026-6238-pre2.patch` | CVE-2026-6238 (prerequisite 2) | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-6238-pre2.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z10-CVE-2026-6238-pre3.patch` | CVE-2026-6238 (prerequisite 3) | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-6238-pre3.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z11-CVE-2026-6238-pre4.patch` | CVE-2026-6238 (prerequisite 4) | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-6238-pre4.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z12-CVE-2026-5435.patch` | CVE-2026-5435 | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-5435.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z13-CVE-2026-6238-1.patch` | CVE-2026-6238 (part 1) | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-6238-1.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z14-CVE-2026-19542.patch` | CVE-2026-19542 | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-19542.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z15-CVE-2026-6368.patch` | CVE-2026-6368 | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-6368.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z16-CVE-2026-6791.patch` | CVE-2026-6791 | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-6791.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z17-CVE-2026-77117-1.patch` | CVE-2026-77117 (part 1) | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-77117-1.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z18-CVE-2026-80489.patch` | CVE-2026-80489 | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-80489.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z19-CVE-2026-18374.patch` | CVE-2026-18374 | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-18374.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z20-CVE-2026-8674.patch` | CVE-2026-8674 | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-8674.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z21-CVE-2026-86805_95818.patch` | CVE-2026-86805, CVE-2026-95818 | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-86805_95818.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z22-CVE-2026-97399.patch` | CVE-2026-97399 | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-97399.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z23-CVE-2026-84243.patch` | CVE-2026-84243 | [Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-84243.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z24-CVE-2026-121757.patch` | CVE-2026-121757 | [upstream release/2.41/master commit cc68b2840b](https://sourceware.org/git/?p=glibc.git;a=commit;h=cc68b2840b) | yes |
| `z25-CVE-2026-122054.patch` | CVE-2026-122054 | [upstream commit c580e6466d (glibc 2.32)](https://sourceware.org/git/?p=glibc.git;a=commit;h=c580e6466d6da8262820cdbad19f32c5546226cf) | yes |
| `z26-CVE-2026-89092.patch` | CVE-2026-89092 | [upstream release/2.41/master commit fa3ea03623](https://sourceware.org/git/?p=glibc.git;a=commit;h=fa3ea03623) |  |
| `z27-regex-bz34949.patch` | regex bz34949 | [upstream master commit e60a3aa4dc](https://sourceware.org/git/?p=glibc.git;a=commit;h=e60a3aa4dc7ca30ce621e2898a2eb16630405419) | yes |
| `z28-CVE-2026-146838.patch` | CVE-2026-146838 | [upstream](https://sourceware.org/git/?p=glibc.git;a=commit;h=622b721b2376ca512bcc4e671c26f1de9555d9a8) (GLIBC-SA-2026-0036) |  |
