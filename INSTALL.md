# Install

Paste the blocks into a root shell (`sudo -i`) on the host. `TAG` is the newest
release for the host's Ubuntu version (`focal-<date>`, `bionic-<date>` or `xenial-<date>`).

```bash
. /etc/os-release && echo $VERSION_CODENAME     # focal, bionic or xenial
TAG=$VERSION_CODENAME-YYYY-MM-DD
REL=https://github.com/macskas/glibc-ubuntu-legacy/releases/download/$TAG
mkdir -p /root/debs/$TAG && cd /root/debs/$TAG
curl -fsSL https://github.com/macskas.gpg | gpg --import
curl -fsSLO "$REL/SHA256SUMS" && curl -fsSLO "$REL/SHA256SUMS.asc"
gpg --verify SHA256SUMS.asc SHA256SUMS

dpkg-query -W -f='${Status} ${Package}\n' | awk '$1 == "install" && $3 == "installed" {print $4}' > installed

fetch() {
  awk 'NR == FNR {want[$1]; next} {n = $2; sub(/_.*/, "", n)} n in want && $2 ~ /\.deb$/ {print $2}' - SHA256SUMS |
  while read -r f; do
    [ -f "$f" ] || curl -fsSLO "$REL/$f" || return 1
    grep "  $f\$" SHA256SUMS | sha256sum -c --quiet - >&2 || return 1
    echo "./$f"
  done
}
```

`gpg --verify` has to print `Good signature` with the fingerprint from [SECURITY.md](SECURITY.md); otherwise
stop. `installed` lists the installed packages (the `ii` lines of `dpkg -l`; held packages are left out).
`fetch` reads package names, downloads the debs of the release with those names, checks them against
`SHA256SUMS` and prints their paths. A failed download or checksum prints nothing, so the install line after it
does nothing.

## Upgrade

Upgrades every installed glibc package in one step (they depend on each other's exact version) and installs
nothing new:

```bash
L=$(fetch < installed) && echo "$L" && apt-get install --no-install-recommends $L
reboot
```

Check the printed list before answering apt. Until the reboot, running programs keep the old libc;
`needrestart` (or `checkrestart`) lists them if a reboot has to wait. Run the same lines again for a newer
release.

## Back to Ubuntu's glibc

```bash
case $VERSION_CODENAME in focal) V=2.31-0ubuntu9.18 ;; bionic) V=2.27-3ubuntu1.6 ;; xenial) V=2.23-0ubuntu11.3 ;; esac
apt-get install --allow-downgrades $(dpkg-query -W -f='${Package} ${Version}\n' | awk -v v=$V '$2 == v"+local1" {print $1"="v}')
reboot
```

Ubuntu's version must still be downloadable from the host's configured archive (it is, unless the mirror was
changed).
