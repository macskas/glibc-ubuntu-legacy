# glibc security updates for Ubuntu 16.04, 18.04 and 20.04

Patched `libc6` / glibc packages for Ubuntu 16.04 (xenial), 18.04 (bionic) and 20.04 (focal) that no longer get
glibc fixes without Ubuntu Pro (ESM). Ready-to-install `.deb` files, the patches, and where each one comes from.

The public archives of these releases stop at the versions below, and several 2026 glibc advisories (USN-9730-1
and later) were fixed by Ubuntu for 22.04 and newer only. This repository takes the last public glibc of each
release unchanged and adds the security fixes that Ubuntu's CVE tracker lists as missing there, each taken from
an existing fix (upstream glibc, Ubuntu 22.04, Debian ELTS, RHEL 8) and backported where needed. If you run one
of these releases without an Ubuntu Pro subscription, `apt` will not bring you these fixes.

| Release | Base (last public) | This build | Patches |
|---|---|---|---|
| [20.04 focal](focal/) | `2.31-0ubuntu9.18` | `2.31-0ubuntu9.18+local1` | 34 |
| [18.04 bionic](bionic/) | `2.27-3ubuntu1.6` | `2.27-3ubuntu1.6+local1` | 49 |
| [16.04 xenial](xenial/) | `2.23-0ubuntu11.3` | `2.23-0ubuntu11.3+local1` | 56 |

Package names, sonames and packaging are Ubuntu's own, so the packages upgrade the installed ones in place. An ESM
update (a higher Ubuntu revision) supersedes them. Installing: [INSTALL.md](INSTALL.md). Website, with a page per
CVE: <https://macskas.github.io/glibc-ubuntu-legacy/>.

## Contents

| Path | What |
|---|---|
| `<release>/README.md` | every patch with the CVE it fixes, where it comes from, and whether it had to be adapted |
| `<release>/patches/`, `<release>/series` | the patches, in the order they are applied |
| `<release>/SHA256SUMS.src` | checksums of Ubuntu's source package the build starts from |
| Releases | `<release>-<date>`: the binary packages, the full source package (`.dsc`, `.orig.tar.xz`, `.debian.tar.xz`), `SHA256SUMS` and its signature |

## Covered CVEs

Source of the list: [ubuntu-cve-tracker](https://git.launchpad.net/ubuntu-cve-tracker) (checked 2026-12-11),
every glibc CVE whose state for xenial, bionic or focal is ESM-only, `needed`, `needs-triage` or `deferred`.
Ubuntu's `negligible` and `ignored` ones are not included. ✅ patched here, (public) already fixed in the base
package, n/a code not present in that version, ❌ open.

| CVE | 16.04 | 18.04 | 20.04 |
|---|---|---|---|
| CVE-2016-10228 | ✅ | (public) | (public) |
| CVE-2017-12132 | ✅ | (public) | (public) |
| CVE-2019-25013 | ✅ | (public) | (public) |
| CVE-2020-27618 | ✅ | (public) | (public) |
| CVE-2021-3326 | ✅ | (public) | (public) |
| CVE-2021-3999 | ✅ | (public) | (public) |
| CVE-2021-27645 | ✅ | ✅ | (public) |
| CVE-2021-35942 | ✅ | (public) | (public) |
| CVE-2022-23218 | ✅ | (public) | (public) |
| CVE-2022-23219 | ✅ | (public) | (public) |
| CVE-2023-4806 | ✅ | ✅ | (public) |
| CVE-2023-4813 | ❌ | ✅ | (public) |
| CVE-2024-2961 | ✅ | ✅ | (public) |
| CVE-2024-33599 | ✅ | ✅ | (public) |
| CVE-2024-33600 | ✅ | ✅ | (public) |
| CVE-2024-33601 | ✅ | ✅ | (public) |
| CVE-2024-33602 | ✅ | ✅ | (public) |
| CVE-2025-0395 | ✅ | ✅ | (public) |
| CVE-2025-4802 | n/a | ✅ | (public) |
| CVE-2025-8058 | ✅ | ✅ | ✅ |
| CVE-2025-15281 | ✅ | ✅ | ✅ |
| CVE-2026-0861 | n/a | n/a | ✅ |
| CVE-2026-0915 | ✅ | ✅ | ✅ |
| CVE-2026-4046 | ✅ | ✅ | ✅ |
| CVE-2026-5435 | ✅ | ✅ | ✅ |
| CVE-2026-5450 | ✅ | ✅ | ✅ |
| CVE-2026-5928 | ✅ | ✅ | ✅ |
| CVE-2026-6238 | ✅ | ✅ | ✅ |
| CVE-2026-6368 | ✅ | ✅ | ✅ |
| CVE-2026-6791 | ✅ | ✅ | ✅ |
| CVE-2026-8674 | n/a | ✅ | ✅ |
| CVE-2026-18374 | ✅ | ✅ | ✅ |
| CVE-2026-19542 | ✅ | ✅ | ✅ |
| CVE-2026-77117 | ✅ | ✅ | ✅ |
| CVE-2026-80489 | ✅ | ✅ | ✅ |
| CVE-2026-84243 | ✅ | ✅ | ✅ |
| CVE-2026-86805 | ✅ | ✅ | ✅ |
| CVE-2026-89092 | ✅ | ✅ | ✅ |
| CVE-2026-95818 | ✅ | ✅ | ✅ |
| CVE-2026-97399 | n/a | n/a | ✅ |
| CVE-2026-100290 | ✅ | ✅ | ✅ |
| CVE-2026-115819 | ✅ | ✅ | ✅ |
| CVE-2026-121757 | ✅ | ✅ | ✅ |
| CVE-2026-121758 | ✅ | ✅ | ✅ |
| CVE-2026-122054 | ✅ | ✅ | ✅ |
| CVE-2026-124024 | ✅ | ✅ | ✅ |
| CVE-2026-126765 | ✅ | ✅ | ✅ |
| CVE-2026-136270 | ✅ | ✅ | ✅ |
| CVE-2026-145112 | ❌ | ❌ | ❌ |
| CVE-2026-146837 | ❌ | ❌ | ❌ |
| CVE-2026-146838 | ✅ | ✅ | ✅ |

Open:

- CVE-2023-4813 on 16.04 (low): only reachable with a `gethostbyname4_r` NSS module and `[SUCCESS=continue]` in
  the `hosts` line of `nsswitch.conf`, which is not the default. The existing fixes rewrite getaddrinfo's
  memory handling on top of 2.26+ code; they were not rewritten for 2.23. Avoid `SUCCESS=continue` in `hosts`.
- CVE-2026-145112 (low) and CVE-2026-146837: no upstream fix yet. They will be added once there is one.

Also patched, without a CVE: upstream regex fixes for crashes after a failed memory allocation (bug 34949,
BZ 18040, BZ 24844, bug 25149 where present), and the nscd changes the CVE-2024-336xx fixes depend on (BZ 23178,
23520, 27462, 22342, read lock).

## Where the patches come from

Nearest glibc version first. Each patch keeps its original header and gets `Origin:`, `Last-Update:` and, when
it had to be changed, a `Note:` line. Only code is taken: new regression tests, test data, test Makefile
entries, NEWS and ChangeLog hunks are left out.

| Source | Used for |
|---|---|
| [Ubuntu jammy glibc 2.35-0ubuntu3.19](https://launchpad.net/ubuntu/+source/glibc/2.35-0ubuntu3.19) | USN-9730-1 and the other 2026 CVEs that have no older backport |
| [Debian ELTS](https://deb.freexian.com/extended-lts/pool/main/g/glibc/) stretch 2.24, buster 2.28, bullseye 2.31 | 2016–2025 CVEs for 16.04 (stretch), 2024–2025 for 18.04 (buster), the ESM-only set for 20.04 (bullseye) |
| [RHEL 8 glibc 2.28](https://git.almalinux.org/rpms/glibc) (AlmaLinux `c8`) | 2.28 backports Debian does not have: CVE-2023-4806/4813, CVE-2025-8058/15281, CVE-2026-0915/5435/5450/5928/6238 |
| [upstream glibc](https://sourceware.org/git/glibc.git) | release branches and master commits named in each patch header |

On 16.04 and 18.04 some fixes needed larger changes to fit the older code: getaddrinfo (CVE-2023-4806, and
CVE-2023-4813 on 18.04), ld.so path handling (CVE-2026-86805/95818), `wordexp` (CVE-2026-6791), `tsearch`
(CVE-2026-19542), nscd (CVE-2024-336xx with prerequisites, CVE-2026-89092). Their `Note:` lines say what was
changed.

## Building it yourself

On the release itself (or in its container, e.g. `ubuntu:20.04`), with `deb-src` lines enabled:

```bash
R=focal V=2.31-0ubuntu9.18          # bionic 2.27-3ubuntu1.6, xenial 2.23-0ubuntu11.3
apt-get install build-essential devscripts quilt equivs
apt-get source glibc=$V
sha256sum -c $R/SHA256SUMS.src
cd glibc-*/
for p in $(cat ../$R/series); do
  cp ../$R/patches/$p debian/patches/ && echo $p >> debian/patches/series
done
QUILT_PATCHES=debian/patches quilt push -a
dch -v $V+local1 -D $R --force-distribution "Security fixes, see https://github.com/macskas/glibc-ubuntu-legacy"
mk-build-deps -i -r debian/control
dpkg-buildpackage -us -uc -b
```

The build runs glibc's own test suite. In a container a few tests fail for reasons unrelated to the patches
(`tst-personality` and `tst-clock2` need permissions a container does not have; on a much newer host kernel
`tst-preadvwritev2`, `tst-preadvwritev64v2` and `tst-minsigstksz-1/-2` fail too), and Ubuntu's packaging stops
the build on any unexpected failure. Check the failures, then rebuild with `DEB_BUILD_OPTIONS=nocheck`.

## Testing

Each release was built with glibc's full test suite; the only new failures were the container and kernel ones
above, none in patched code. On top of that, each fixed CVE has a check that looks for the faulty behaviour
directly (without exploiting it): on Ubuntu's stock packages every check reports the bug on all three releases,
on these packages none does. Smoke checks after installing: iconv, `grep -E`, shell globbing, `locale-gen` and
a program in a generated UTF-8 locale, NSS lookups (`getent`), apt.

These packages are not affiliated with Canonical or the glibc project. They come with no warranty; read the
patches before relying on them.

## License

glibc and the patches are under glibc's licenses (LGPL-2.1-or-later for the library, see `COPYING*` in the
source package); each patch keeps its author. Everything else in this repository (READMEs, install
instructions): [MIT](LICENSE).
