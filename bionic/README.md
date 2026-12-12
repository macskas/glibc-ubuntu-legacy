# Ubuntu 18.04 (bionic): glibc 2.27-3ubuntu1.6+local1

Base: Ubuntu's last public glibc for bionic, `2.27-3ubuntu1.6` (`apt-get source glibc=2.27-3ubuntu1.6`, checksums in
[`SHA256SUMS.src`](SHA256SUMS.src)). Everything in it is left as it is; the 49 patches below are added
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
| `z01-CVE-2023-4813.patch` | CVE-2023-4813 | AlmaLinux c8 glibc 2.28-251.40, SOURCES/glibc-RHEL-2435.patch (upstream 228cdb00a045) | yes |
| `z02-CVE-2023-4806.patch` | CVE-2023-4806 | AlmaLinux c8 glibc 2.28-251.40, SOURCES/glibc-RHEL-2423.patch (upstream 973fe93a5675) |  |
| `z03-CVE-2024-2961.patch` | CVE-2024-2961 | Debian buster ELTS glibc 2.28-10+deb10u5, debian/patches/all/git-0001-iconv-ISO-2022-CN-EXT-fix-out-of-bound-writes-when-w.patch |  |
| `z04-CVE-2024-33599.patch` | CVE-2024-33599 | Debian buster ELTS glibc 2.28-10+deb10u5, debian/patches/all/git-0001-CVE-2024-33599-nscd-Stack-based-buffer-overflow-in-n.patch |  |
| `z05-nscd-bz23178-sendfile-removal.patch` | nscd bz23178 sendfile removal | upstream glibc 8c78faa9ef5c (2.28), prerequisite so the 2.28 nscd CVE-2024-3360x patches apply | yes |
| `z06-CVE-2024-33600-1.patch` | CVE-2024-33600 (part 1) | Debian buster ELTS glibc 2.28-10+deb10u5, debian/patches/all/git-0002-CVE-2024-33600-nscd-Do-not-send-missing-not-found-re.patch |  |
| `z07-CVE-2024-33600-2.patch` | CVE-2024-33600 (part 2) | Debian buster ELTS glibc 2.28-10+deb10u5, debian/patches/all/git-0003-CVE-2024-33600-nscd-Avoid-null-pointer-crashes-after.patch |  |
| `z08-nscd-bz23520.patch` | nscd bz23520 | upstream glibc release/2.28 7d174f5353 (master 745664bd79), prerequisite for CVE-2024-33601/33602 | yes |
| `z09-CVE-2021-27645.patch` | CVE-2021-27645 | upstream glibc release/2.28 4352eb4e5d (master dca565886b), BZ #27462 | yes |
| `z10-CVE-2024-33601-33602.patch` | CVE-2024-33601, CVE-2024-33602 | Debian buster ELTS glibc 2.28-10+deb10u5, debian/patches/all/git-0004-CVE-2024-33601-CVE-2024-33602-nscd-netgroup-Use-two-.patch |  |
| `z11-CVE-2024-33601-33602-post.patch` | CVE-2024-33601, CVE-2024-33602 (follow-up) | Debian buster ELTS glibc 2.28-10+deb10u5, debian/patches/all/git-0005-nscd-Use-time_t-for-return-type-of-addgetnetgrentX.patch |  |
| `z12-CVE-2025-0395-1.patch` | CVE-2025-0395 (part 1) | Debian buster ELTS glibc 2.28-10+deb10u5, debian/patches/any/local-CVE-2025-0395-1.diff |  |
| `z13-CVE-2025-4802.patch` | CVE-2025-4802 | Debian buster ELTS glibc 2.28-10+deb10u5, debian/patches/any/local-CVE-2025-4802-7.diff (-1..-6, -8: test support and test only, not taken) |  |
| `z14-CVE-2025-15281.patch` | CVE-2025-15281 | AlmaLinux c8 glibc 2.28-251.40, SOURCES/glibc-RHEL-142787-1.patch (upstream 2.31 branch 28eb5caf89) |  |
| `z15-CVE-2025-8058.patch` | CVE-2025-8058 | AlmaLinux c8 glibc 2.28-251.40, SOURCES/glibc-RHEL-105326.patch |  |
| `z16-CVE-2026-0915.patch` | CVE-2026-0915 | AlmaLinux c8 glibc 2.28-251.40, SOURCES/glibc-RHEL-141849.patch |  |
| `z17-CVE-2026-4046.patch` | CVE-2026-4046 | [upstream](https://sourceware.org/git/?p=glibc.git;a=commit;h=7abd383d439dc348419a9fd526d42ea4591e8aaf) |  |
| `z18-CVE-2026-6238-pre1.patch` | CVE-2026-6238 (prerequisite 1) | AlmaLinux c8 glibc 2.28-251.40, SOURCES/glibc-RHEL-181724-1.patch |  |
| `z19-CVE-2026-6238-pre2.patch` | CVE-2026-6238 (prerequisite 2) | AlmaLinux c8 glibc 2.28-251.40, SOURCES/glibc-RHEL-181724-2.patch |  |
| `z20-CVE-2026-6238-pre3.patch` | CVE-2026-6238 (prerequisite 3) | AlmaLinux c8 glibc 2.28-251.40, SOURCES/glibc-RHEL-181724-3.patch |  |
| `z21-CVE-2026-6238-pre4.patch` | CVE-2026-6238 (prerequisite 4) | AlmaLinux c8 glibc 2.28-251.40, SOURCES/glibc-RHEL-181724-4.patch |  |
| `z22-CVE-2026-5435.patch` | CVE-2026-5435 | AlmaLinux c8 glibc 2.28-251.40, SOURCES/glibc-RHEL-181724-5.patch |  |
| `z23-CVE-2026-6238.patch` | CVE-2026-6238 | AlmaLinux c8 glibc 2.28-251.40, SOURCES/glibc-RHEL-181724-6.patch |  |
| `z24-CVE-2026-5450.patch` | CVE-2026-5450 | AlmaLinux c8 glibc 2.28-251.40, SOURCES/glibc-RHEL-172700-1.patch |  |
| `z25-CVE-2026-5928.patch` | CVE-2026-5928 | AlmaLinux c8 glibc 2.28-251.40, SOURCES/glibc-RHEL-181725.patch |  |
| `z26-CVE-2026-6368.patch` | CVE-2026-6368 | Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-6368.patch | yes |
| `z27-CVE-2026-6791.patch` | CVE-2026-6791 | Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-6791.patch | yes |
| `z28-CVE-2026-18374.patch` | CVE-2026-18374 | Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-18374.patch |  |
| `z29-CVE-2026-19542.patch` | CVE-2026-19542 | Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-19542.patch |  |
| `z30-CVE-2026-77117.patch` | CVE-2026-77117 | Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-77117-1.patch |  |
| `z31-CVE-2026-80489.patch` | CVE-2026-80489 | Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-80489.patch |  |
| `z32-CVE-2026-84243.patch` | CVE-2026-84243 | Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-84243.patch |  |
| `z33-CVE-2026-8674.patch` | CVE-2026-8674 | Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-8674.patch |  |
| `z34-CVE-2026-86805_95818.patch` | CVE-2026-86805, CVE-2026-95818 | Ubuntu jammy glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-86805_95818.patch | yes |
| `z35-CVE-2026-121757.patch` | CVE-2026-121757 | upstream glibc release/2.41 cc68b2840b (master ceaaea8ac1) |  |
| `z36-CVE-2026-122054.patch` | CVE-2026-122054 | upstream glibc c580e6466d (2.32, BZ #25734) |  |
| `z37-CVE-2026-89092.patch` | CVE-2026-89092 | upstream glibc release/2.41 fa3ea03623 (master cbf59b8366) |  |
| `z38-regex-bz34949.patch` | regex bz34949 | upstream glibc master e60a3aa4dc (no CVE) | yes |
| `z39-regex-storage-exhaustion.patch` | regex storage exhaustion | upstream glibc ef202e530c (2.28, gnulib sync) | yes |
| `z40-regex-heap-use-after-free.patch` | regex heap use after free | upstream glibc 077caf61d8 (2.28, gnulib sync) | yes |
| `z41-regex-bz25149.patch` | regex bz25149 | upstream glibc fc141ea78e (2.31, bug 25149) | yes |
| `z42-regex-bz24844.patch` | regex bz24844 | upstream glibc 8a80ee5e2b (2.31, BZ #24844) | yes |
| `z43-CVE-2026-146838.patch` | CVE-2026-146838 | [upstream](https://sourceware.org/git/?p=glibc.git;a=commit;h=622b721b2376ca512bcc4e671c26f1de9555d9a8) (GLIBC-SA-2026-0036) |  |
