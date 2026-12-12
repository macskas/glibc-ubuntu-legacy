# Ubuntu 16.04 (xenial): glibc 2.23-0ubuntu11.3+local1

Base: Ubuntu's last public glibc for xenial, `2.23-0ubuntu11.3` (`apt-get source glibc=2.23-0ubuntu11.3`, checksums in
[`SHA256SUMS.src`](SHA256SUMS.src)). Everything in it is left as it is; the 56 patches below are added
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
| `z01-CVE-2016-10228.patch` | CVE-2016-10228 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-CVE-2016-10228-Rewrite-iconv-option-parsing-BZ-19519.diff](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z02-CVE-2017-12132.patch` | CVE-2017-12132 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-CVE-2017-12132-resolv-Reduce-EDNS-payload-size-to-1200-bytes-BZ-213.diff](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z03-CVE-2019-25013.patch` | CVE-2019-25013 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-CVE-2019-25013-Fix-buffer-overrun-in-EUC-KR-conversion-module-bz-24.diff](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z04-CVE-2020-27618.patch` | CVE-2020-27618 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-CVE-2020-27618-iconv-Accept-redundant-shift-sequences-in-IBM1364-BZ.diff](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z05-CVE-2021-3326.patch` | CVE-2021-3326 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-CVE-2021-3326-Fix-assertion-failure-in-ISO-2022-JP-3-module-.diff](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z06-CVE-2021-3999.patch` | CVE-2021-3999 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-CVE-2021-3999-getcwd-Set-errno-to-ERANGE-for-size-1.diff](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z07-CVE-2021-35942.patch` | CVE-2021-35942 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-CVE-2021-35942-wordexp-handle-overflow-in-positional-parameter-numb.diff](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z08-CVE-2022-23218.patch` | CVE-2022-23218 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-CVE-2022-23218-Buffer-overflow-in-sunrpc-svcunix_cre.diff](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z09-CVE-2022-23219.patch` | CVE-2022-23219 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-CVE-2022-23219-Buffer-overflow-in-sunrpc-clnt_create.diff](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z10-CVE-2024-2961.patch` | CVE-2024-2961 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-0004-iconv-ISO-2022-CN-EXT-fix-out-of-bound-writes-when-w.patch](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z11-CVE-2024-33599.patch` | CVE-2024-33599 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-0001-CVE-2024-33599-nscd-Stack-based-buffer-overflow-in-n.patch](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z12-nscd-BZ23178.patch` | nscd BZ23178 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-0002-Fix-concurrent-changes-on-nscd-aware-files-BZ-23178.patch](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z13-CVE-2024-33600-1.patch` | CVE-2024-33600 (part 1) | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-0003-CVE-2024-33600-nscd-Do-not-send-missing-not-found-re.patch](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z14-CVE-2024-33600-2.patch` | CVE-2024-33600 (part 2) | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-0004-CVE-2024-33600-nscd-Avoid-null-pointer-crashes-after.patch](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z15-nscd-read-lock.patch` | nscd read lock | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-0005-nscd-Release-read-lock-after-resetting-timeout.patch](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z16-nscd-BZ22342.patch` | nscd BZ22342 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-0006-BZ-22342-Fix-netgroup-cache-keys.patch](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z17-nscd-BZ23520.patch` | nscd BZ23520 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-0007-nscd-Fix-use-after-free-in-addgetnetgrentX-BZ-23520.patch](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z18-nscd-BZ27462.patch` | nscd BZ27462 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-0008-nscd-Fix-double-free-in-netgroupcache-BZ-27462.patch](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z19-CVE-2024-33601-33602.patch` | CVE-2024-33601, CVE-2024-33602 | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/all/git-0009-CVE-2024-33601-CVE-2024-33602-nscd-netgroup-Use-two-.patch](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z20-CVE-2025-0395-1.patch` | CVE-2025-0395 (part 1) | [Debian stretch ELTS glibc 2.24-11+deb9u8, debian/patches/any/local-CVE-2025-0395-1.diff](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) | yes |
| `z22-CVE-2025-8058.patch` | CVE-2025-8058 | [AlmaLinux c8 glibc 2.28-251.40 (RHEL 8), SOURCES/glibc-RHEL-105326.patch](https://git.almalinux.org/rpms/glibc) (branch c8) | yes |
| `z23-CVE-2026-0915.patch` | CVE-2026-0915 | [AlmaLinux c8 glibc 2.28-251.40 (RHEL 8), SOURCES/glibc-RHEL-141849.patch](https://git.almalinux.org/rpms/glibc) (branch c8) | yes |
| `z24-CVE-2025-15281.patch` | CVE-2025-15281 | [AlmaLinux c8 glibc 2.28-251.40 (RHEL 8), SOURCES/glibc-RHEL-142787-1.patch](https://git.almalinux.org/rpms/glibc) (branch c8) | yes |
| `z25-CVE-2026-4046.patch` | CVE-2026-4046 | [AlmaLinux c8 glibc 2.28-251.40 (RHEL 8), SOURCES/glibc-RHEL-162891-4.patch](https://git.almalinux.org/rpms/glibc) (branch c8) | yes |
| `z26-CVE-2026-5450.patch` | CVE-2026-5450 | [AlmaLinux c8 glibc 2.28-251.40 (RHEL 8), SOURCES/glibc-RHEL-172700-1.patch](https://git.almalinux.org/rpms/glibc) (branch c8) | yes |
| `z27-CVE-2026-5928.patch` | CVE-2026-5928 | [AlmaLinux c8 glibc 2.28-251.40 (RHEL 8), SOURCES/glibc-RHEL-181725.patch](https://git.almalinux.org/rpms/glibc) (branch c8) | yes |
| `z28-CVE-2026-6238-pre1.patch` | CVE-2026-6238 (prerequisite 1) | [AlmaLinux c8 glibc 2.28-251.40 (RHEL 8), SOURCES/glibc-RHEL-181724-1.patch](https://git.almalinux.org/rpms/glibc) (branch c8) | yes |
| `z29-CVE-2026-6238-pre2.patch` | CVE-2026-6238 (prerequisite 2) | [AlmaLinux c8 glibc 2.28-251.40 (RHEL 8), SOURCES/glibc-RHEL-181724-2.patch](https://git.almalinux.org/rpms/glibc) (branch c8) | yes |
| `z30-CVE-2026-6238-pre3.patch` | CVE-2026-6238 (prerequisite 3) | [AlmaLinux c8 glibc 2.28-251.40 (RHEL 8), SOURCES/glibc-RHEL-181724-3.patch](https://git.almalinux.org/rpms/glibc) (branch c8) | yes |
| `z31-CVE-2026-6238-pre4.patch` | CVE-2026-6238 (prerequisite 4) | [AlmaLinux c8 glibc 2.28-251.40 (RHEL 8), SOURCES/glibc-RHEL-181724-4.patch](https://git.almalinux.org/rpms/glibc) (branch c8) | yes |
| `z32-CVE-2026-5435.patch` | CVE-2026-5435 | [AlmaLinux c8 glibc 2.28-251.40 (RHEL 8), SOURCES/glibc-RHEL-181724-5.patch](https://git.almalinux.org/rpms/glibc) (branch c8) | yes |
| `z33-CVE-2026-6238.patch` | CVE-2026-6238 | [AlmaLinux c8 glibc 2.28-251.40 (RHEL 8), SOURCES/glibc-RHEL-181724-6.patch](https://git.almalinux.org/rpms/glibc) (branch c8) | yes |
| `z34-CVE-2023-4806.patch` | CVE-2023-4806 | [AlmaLinux c8 glibc 2.28-251.40 (RHEL 8), SOURCES/glibc-RHEL-2423.patch](https://git.almalinux.org/rpms/glibc) (branch c8) | yes |
| `z35-CVE-2026-18374.patch` | CVE-2026-18374 | [Ubuntu glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-18374.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z36-CVE-2026-19542.patch` | CVE-2026-19542 | [Ubuntu glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-19542.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z37-CVE-2026-6368.patch` | CVE-2026-6368 | [Ubuntu glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-6368.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z38-CVE-2026-6791.patch` | CVE-2026-6791 | [Ubuntu glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-6791.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z39-CVE-2026-77117.patch` | CVE-2026-77117 | [Ubuntu glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-77117-1.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z40-CVE-2026-80489.patch` | CVE-2026-80489 | [Ubuntu glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-80489.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z41-CVE-2026-84243.patch` | CVE-2026-84243 | [Ubuntu glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-84243.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z42-CVE-2026-86805-95818.patch` | CVE-2026-86805, CVE-2026-95818 | [Ubuntu glibc 2.35-0ubuntu3.19, debian/patches/CVE-2026-86805_95818.patch](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | yes |
| `z43-CVE-2026-121757.patch` | CVE-2026-121757 | [upstream](https://sourceware.org/git/?p=glibc.git;a=commit;h=cc68b2840b1db99ea520f8a59232d854eb4ba28e) | yes |
| `z44-CVE-2026-122054.patch` | CVE-2026-122054 | [upstream](https://sourceware.org/git/?p=glibc.git;a=commit;h=c580e6466d6da8262820cdbad19f32c5546226cf) | yes |
| `z45-CVE-2026-89092.patch` | CVE-2026-89092 | [upstream](https://sourceware.org/git/?p=glibc.git;a=commit;h=fa3ea0362354af7370abb5fe8c6f31a32a73af8e) | yes |
| `z46-regex-bug34949.patch` | regex bug34949 | [upstream](https://sourceware.org/git/?p=glibc.git;a=commit;h=e60a3aa4dc7ca30ce621e2898a2eb16630405419) | yes |
| `z47-regex-bz18040-uaf.patch` | regex bz18040 uaf | [upstream](https://sourceware.org/git/?p=glibc.git;a=commit;h=077caf61d867d4cab49b5aa42da1611868596fe7) | yes |
| `z48-regex-bz18040-espace.patch` | regex bz18040 espace | [upstream](https://sourceware.org/git/?p=glibc.git;a=commit;h=ef202e530c2384d6a47951ed1c6b63ed945e462f) | yes |
| `z49-regex-bz24844.patch` | regex bz24844 | [upstream](https://sourceware.org/git/?p=glibc.git;a=commit;h=8a80ee5e2bab17a1f8e1e78fab5c33ac7efa8b29) | yes |
| `z50-regex-bz25149.patch` | regex bz25149 | [upstream](https://sourceware.org/git/?p=glibc.git;a=commit;h=fc141ea78ee3d87c67b18488827fe2d89c9343e7) | yes |
| `z51-CVE-2026-146838.patch` | CVE-2026-146838 | [upstream](https://sourceware.org/git/?p=glibc.git;a=commit;h=622b721b2376ca512bcc4e671c26f1de9555d9a8) (GLIBC-SA-2026-0036) |  |
