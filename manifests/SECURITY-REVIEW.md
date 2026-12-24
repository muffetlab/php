# Security review matrix

Do not mark a CVE fixed solely because a source branch is named "security-backports".

For each PHP version and each relevant CVE, record:
- upstream advisory URL and affected version range
- upstream fixing commit (if any)
- backport repository commit containing the change
- exact files/hunks reviewed
- whether a version-specific patch was added
- PHPT or equivalent regression test and result
- build/test date and reviewer
- remaining known limitations

At minimum, explicitly assess CVE-2026-109618 and CVE-2026-109619 **for every
version in scope (5.6, 7.0, 7.1, 7.2, 7.3, 7.4, 8.0, 8.1)**, because backport
coverage does not transfer between minor versions, then check current PHP
advisories and OS-library advisories on the date of each release. The section
below records what upstream commit metadata says about those two CVEs. That is a
patch-present observation, **not** the per-version code review this file asks
for, and its three caveats state what it leaves unassessed.

## Backports patchset

Every series builds from [`shivammathur/php-src-backports`][backports], and the
reviewed unit is the **pinned commit** — not a patch stack kept here. This
section records what could be established about that patchset from outside the
build, and, just as importantly, what could not.

### Source of record and verification method

| Item | Value |
| --- | --- |
| Repository | `https://github.com/shivammathur/php-src-backports.git` |
| Licence | MIT |
| Archived / disabled | no / no |
| Upstream activity | no timestamp in this row: whether a branch head still equals its pin is the pin table below, dated there by its own verification, and `tools/check-pin-drift.sh` re-resolves head and tag peel on every CI run and warns on drift |
| Per-series branches | `PHP-<series>-security-backports` (note: `PHP-7.2-Security-backports` capitalises `S`), plus `PHP-5.6-security-backports-openssl11` |
| Tag style | one annotated tag per series, named after **official PHP's last release** for that series (5.6.40, 7.0.33, 7.1.33, 7.2.34, 7.3.33, 7.4.33, 8.0.30, 8.1.34) |
| Verification method | `git ls-remote --tags` and the GitHub commits/branches API. A manifest pins the **peeled** commit (`refs/tags/<tag>^{}`), which is the object the build checks out by SHA. `tools/check-pin-drift.sh` repeats this comparison on every CI run. |
| Verified on | 2026-12-24 |

Official `php/php-src` made its last release for all eight series: 5.6.40 and
7.0.33 (2019-01-10), 7.1.33 (2019-10-24), 7.2.34 (2020-10-01), 7.3.33
(2021-11-18), 7.4.33 (2022-11-03), 8.0.30 (2023-08-03), 8.1.34 (2025-12-18).
Nothing in that tree receives security fixes any more, which is why this kit
builds from the backports branch even for 8.0 and 8.1.

### Pin table

Each row states the pin, the branch it comes from, and whether that branch has
moved since. "Head == pin" was re-established on 2026-12-24 by resolving the
branch head and the tag's peeled commit (`git ls-remote`) and comparing them;
the pins moved with the 2026-12-18 branch tails recorded in *Pin refresh
2026-12-24* below.

| Version | Tag | Pinned commit (peeled) | Branch | Head == pin | Head commit date |
| --- | --- | --- | --- | --- | --- |
| 5.6 | 5.6.40 | `04fbf9492ad4e7f443392f7a69622af95e3f1188` | `PHP-5.6-security-backports-openssl11` | yes | 2026-12-18 |
| 7.0 | 7.0.33 | `a77ca9178c2ab613e3503ca9cf42327fa737b040` | `PHP-7.0-security-backports` | yes | 2026-12-18 |
| 7.1 | 7.1.33 | `751a652c6ab96a2a6df14c7061c1a9e4bead307a` | `PHP-7.1-security-backports` | yes | 2026-12-18 |
| 7.2 | 7.2.34 | `755b6d483efc536507f6b7feffaa9c1669782913` | `PHP-7.2-Security-backports` | yes | 2026-12-18 |
| 7.3 | 7.3.33 | `bf7eb9c3f8027ef781e4e67f5459bc885d735690` | `PHP-7.3-security-backports` | yes | 2026-12-18 |
| 7.4 | 7.4.33 | `16c792ffdee6416b21b9ceea71feb3ea56867647` | `PHP-7.4-security-backports` | yes | 2026-12-18 |
| 8.0 | 8.0.30 | `27964b7474b63884b8c73239feefb6076919c9b8` | `PHP-8.0-security-backports` | yes | 2026-12-18 |
| 8.1 | 8.1.34 | `437c350d6e0bb93eb7aadf69af6c5bd9573ccd95` | `PHP-8.1-security-backports` | yes | 2026-12-18 |

### Pin refresh 2026-11-26: rebased branches and the November backport wave

`upstream-drift` run 45604064225 (2026-11-25) found all eight release tags
re-pointed: the maintainer rebased every series branch on 2026-11-20 and folded
in the November PHP security-backport wave. The table above is the new pin set,
and each branch head equals its pin. What was reviewed before
`PATCHSET_APPROVED` was re-recorded:

- **Nothing previously reviewed was dropped.** For each series the GitHub
  compare API was run in both directions (`old...new` and `new...old`); every
  commit subject of the old pin — the October maintenance queue (ICU 70.1, the
  minimal OpenSSL 3.0 patch, bug #79589, `ZEND_SIGNED_MULTIPLY_LONG` and
  pthreads cross-compiling on 5.6, ITIMER_REAL timeouts, GH-14834, the
  `register`-keyword removal, the libxml2 2.13.2 backport, OpenSSL 4
  compatibility, the ldap default-host change on 5.6) and the bailout fix —
  reappears in the new history, rebased with its original date. The rebased
  bailout commits carry the same file counts as the 2026-10-30 review recorded
  (13/16/16/16/17/17/17/23); 7.2 and 7.3 each gained a follow-up "missing in
  previous Avoid state corruption via bailout" commit.
- **What is new** is the wave itself: 29 (5.6), 33 (7.0), 32 (7.1), 33 (7.2),
  33 (7.3), 16 (7.4), 15 (8.0) and 14 (8.1) distinct GHSA fixes, NEWS merges
  from the 8.1.31–8.1.34, 8.2.31–8.2.34 and 8.3.19 releases, and their test
  adaptations — 131–245 files changed net per series.
- **What this does not establish:** parity was checked at commit-subject and
  file-count level, not hunk by hunk, and the new GHSA hunks were not read line
  by line. The CI chain run on the new pins is the build/test evidence for this
  refresh, as the 2026-11-01 run was for the previous pins.

Base digests moved with the pins, as resolved by the same drift run:
`debian:bookworm-slim` `734a72b3… → e67eeead…` (7.0–7.3) and
`debian:trixie-slim` `a72b4433… → 8aa5a7bf…` (7.4–8.1). 5.6's frozen
`bullseye-slim` digest is current and unchanged; `OPENSSL_ROUTE` is untouched
everywhere.

### Pin refresh 2026-12-24: the December security wave and the PEAR installer pin

`upstream-drift` run 51290951748 (check 2026-12-23 08:51:21 UTC, Issue #2)
found all eight release tags re-pointed again. `git ls-remote` confirms every
branch head equals its peeled tag commit, and the pin table above is the new
set; `PATCHSET_APPROVED` is re-recorded for these commits. The GitHub compare
API was run in both directions (`old...new`, `new...old`) for each series:

- **Nothing previously reviewed was dropped.** Each series moved ahead by 92
  (5.6), 75 (7.0), 73 (7.1), 72 (7.2), 72 (7.3), 58 (7.4), 58 (8.0) and 46
  (8.1) commits, with 16, 15, 14, 15, 17, 14, 13 and 6 commits respectively
  left behind by the rebase. All left-behind commits reappear in the new
  history under a fresh SHA with their original subject and date, or under an
  explicit successor. Three were renamed or split: the 5.6 Phar/ZTS cleanup
  `0a13dd4886` (`ext/phar/tar.c`, `ext/phar/util.c`) split into
  `0b7bbfe324` (`ext/phar/util.c`) and `960c29f6ec` ("Fix GHSA-j3wh-g957-2m85:
  ZTS build", `ext/phar/tar.c`); "Restrict SOAP element lookups to XML element
  nodes" on 7.2/7.3 was refined by `4e285e1273` / `174dda1c25`
  ("ext/soap: fix DTD node being matched as an element", GH-25628, adding
  `XML_ELEMENT_NODE` checks in `node_is_equal_ex()` and
  `get_node_with_attribute_ex()`); and "Release the PostgreSQL conversion
  buffer when escaping fails" became `56095738e5` / `d0dfe695d6` ("Fix
  GHSA-hrwm-9436-5mv3: release the escaped string when escaping fails").
  Net diff per series is 163–272 files.
- **What is new** is the December wave, mostly dated 2026-11-30 → 2026-12-18 in
  upstream commit metadata: `GHSA-626f-5vcj-8h2p` (request temp files left on
  disk when a request ends abnormally, including a `zend_on_hard_exit` hook),
  `GHSA-q8fm-p8fx-h6r6` (FPM `status.html` XSS via `innerHTML`, switched to
  `textContent`), `GHSA-2j6r-mvv5-p6pf` (unbounded recursion in ext/soap schema
  group/attributeGroup fix-up), `GHSA-q3c8-9r63-7m6r` (Apache request after an
  included script bails out), `GHSA-r6x9-5r99-36j7` follow-ups on mysqlnd
  prepare EOF error paths (5.6–7.2), `GHSA-8w5p-3fr7-83xp` (7.4 Windows
  decoder `zend_bool`), `GHSA-jh9v-8282-q3w8` (7.4/8.0 Firebird BLOB read
  failure), and `GHSA-2cjx-4p9f-p5vq` (8.1 late transition loops); plus
  GH-24319 (atomic OPcache hash entry publication), FPM scoreboard
  null-dereference and status-copy fixes (7.3–8.1), mysqlnd packet/scramble/
  row/prepare hardening, FastCGI padding consumption on empty STDIN/PARAMS,
  stream and Windows temp-file cleanup, the `apache2handler` test framework,
  EOL-branch test adaptations, and NEWS from 8.2.37.
- **Head commit of all eight branches is a supply-chain pin:**
  `Pin the PEAR installer to a pearweb_phars commit` replaces
  `http://pear.php.net/install-pear-nozlib.phar` with
  `https://raw.githubusercontent.com/pear/pearweb_phars/72aa5f771f56aaf826641b21159453f993e44450/install-pear-nozlib.phar`
  in `pear/Makefile.frag` (all three `wget`/`fetch`/`fetch.php` branches),
  because the pear.php.net endpoint could return HTTP 200 with an empty body.
  That is HTTPS plus a fixed revision for the installer PHAR, not a new
  dependency.
- **The bailout mitigation for CVE-2026-109618 / CVE-2026-109619 is still in
  every pinned history** — it is not among the rebased-away commits in any
  series — so the table and three caveats below continue to apply unchanged.
- **What this does not establish:** parity was checked at commit-subject,
  file-list and selective patch level, not hunk by hunk across all 163–272
  changed files, and the December GHSA hunks were not read line by line. No
  local Docker build, registry digest resolution or CI chain has run on these
  exact pins and base digests at review time (this review machine has no
  Docker Hub access); landing this commit triggers the CI chain that supplies
  the build/test evidence.

Base digests moved with the pins, as resolved by drift run 51290951748:
`debian:bookworm-slim` `e67eeead… → 8fc23199…` (7.0–7.3) and
`debian:trixie-slim` `8aa5a7bf… → faa19aad…` (7.4–8.1). 5.6's frozen
`bullseye-slim` digest `e5b6442d…` is still current; `OPENSSL_ROUTE` is
untouched everywhere. Following a Debian tag is a reviewed base change: the
CI verification suite (smoke, extensions, Composer, OS CVE gate) and
[`OS-CVE-STATUS.md`](OS-CVE-STATUS.md) must be re-checked against the new
bookworm/trixie package closure before a release is cut from these manifests.

### 2026-12-24 CI follow-up: PEAR installer prefetch aligned with the pin

The first CI build on these pins failed at the PECL step with
`/opt/php/bin/pear: not found`. Cause: the Dockerfile prefetched
`http://pear.php.net/install-pear-nozlib.phar` into
`pear/install-pear-nozlib.phar` before `make install`, and that endpoint now
returns HTTP 200 with a 0-byte body (verified directly). The empty local copy
pre-empted the pinned `pear/Makefile.frag`'s own fetch from `pearweb_phars`,
so PEAR was never installed. The Dockerfile now prefetches the same fixed
`pearweb_phars` revision as upstream, requires `-s` (non-empty) before
continuing, and records that URL in `BUILD-PEAR` with
`pear_installer_pinned=yes`. No manifest pin changed; the verification chain
must be re-run on this Dockerfile to re-establish `tested-in-CI` for the new
pins and bases.

### CVE-2026-109618 / CVE-2026-109619 in the pinned commits

All eight pins are the tip of their series branch, and the
bailout/state-corruption fix is present in every pinned history. At the
2026-10-30 review it was the head commit of each pin; after the 2026-11-20
rebases it sits mid-history and 5.6–7.3 changed route (see the table and the
note below). Read from upstream commit metadata:

| Version | Bailout commit subject | Stated provenance | Files touched |
| --- | --- | --- | --- |
| 5.6 | Avoid state corruption via bailout | "Minimal mitigation for EOL version"; `Fix GHSA-w8hw-w9fx-j79w (CVE-2026-109618)`, `Fix GHSA-6wmf-4rv5-p3rp (CVE-2026-109619)`; "Backported from the PHP 7.4 version" with a per-version adaptation list; cherry-picked from 7.4's bailout commit | 13 |
| 7.0 | … same subject | as 5.6, adapted for the pre-7.2 shutdown paths | 16 |
| 7.1 | … same subject | as 7.0 | 16 |
| 7.2 | … same subject | cherry-picks of the 7.4 and 7.3 bailout commits, plus a follow-up "missing in previous" commit | 16 (+1) |
| 7.3 | … same subject | cherry-pick of the 7.4 bailout commit, plus a follow-up "missing in previous" commit | 17 (+1) |
| 7.4 | Avoid state corruption via bailout | "Minimal mitigation for EOL version"; same GHSA/CVE labels; cherry-picked from upstream `b62095c75da776f46b917a8e2a750d6a21d82a99` | 17 |
| 8.0 | as 7.4 | as 7.4 (own upstream cherry-pick) | 17 |
| 8.1 | as 7.4 | as 7.4 (own upstream cherry-pick) | 23 (under `Zend/` and `ext/opcache/`) |

The rebased messages name upstream fix author Ilija Tovilo as co-author, so
this is the same work as the official fix. The 2026-10-30 review found 5.6–7.3
carrying it from Debian/Sury's patch queue while 7.4+ cherry-picked php/php-src
directly; after the rebase every series traces to the php/php-src mitigation
through the 7.4 commit, and the two-route split is gone. Three caveats that
must survive into any release decision:

1. Upstream labels the fix a **minimal mitigation** for EOL versions, and
   5.6–7.3 reach it through a backport of the 7.4 commit rather than the
   php/php-src commit itself. Whether that is sufficient for a given deployment
   is a reviewer's call, not something this table can settle.
2. "Present in the commit" was established from commit messages, `GHSA`/CVE
   identifiers and file lists. No hunk here was read line by line.
3. No test targets these hunks specifically. Every series has since been built and
   put through the extension/FPM suite in CI (see *Machine-readable version status*
   below), which says the image works; it does not say the bailout fix works.
   Proving *that* needs a repro against the CVE, and none has been run here.

### What else the branch carries (inventory, not assessment)

`patches/<series>` on the fork's `main` branch lists the maintenance patch queue
per series, and the 5.6 branch's own history shows what actually landed. From
`PHP-5.6-security-backports-openssl11` (newest first, 2026-10-09 → 2026-10-24):
the CVE-2026-109618/109619 bailout, LDAP default host, **OpenSSL 4 compatibility
backport**, libxml2 2.13.2 fixes, `register`-keyword removal for modern
compilers, `--with-pear` install fix, `ITIMER_REAL` timeouts, pthreads detection
when cross-compiling, `ZEND_SIGNED_MULTIPLY_LONG` for AArch64, bug #79589
(`ssl3_read_n: unexpected eof`), **a minimal OpenSSL 3.0 patch**, and ICU 70.1
support.

That last pair matters for the route gate. The openssl11-named branch history
contains an OpenSSL 3.0 patch as well, so 5.6 is not *only* OpenSSL 1.1 capable.
This kit nevertheless keeps `OPENSSL_ROUTE=openssl11` for 5.6, because upstream
calls that patch "minimal" and the compile-level evidence below is not a
functional TLS verification. Moving 5.6 onto an OpenSSL 3 base is a reviewed
change to the route gate in `build.sh`, the Dockerfile and this file — with a
build and test run behind it.

### The two PHP 5.6 branches, and what their split says

`git ls-remote --heads` lists two branches: `PHP-5.6-security-backports` and
`PHP-5.6-security-backports-openssl11`. The openssl11 tip is what `5.6.40` peels
to and what this kit pins; the plain branch carries no tag.

Measured on both tips (2026-10-31), the split is not "OpenSSL 1.1 vs 3.x": both
carry the same six-line OpenSSL 3.0 compile patch, and neither contains a
`0x30000000L` guard or provider API reference. What `-openssl11` uniquely adds
is the out-of-tree OpenSSL 1.1 backport (opaque-struct accessors, config
handling) and OpenSSL 4 anticipation; the plain branch's newest thresholds are
1.0.x and its `SSL_library_init()` call is unguarded. The tips share no
ancestry, but every plain-only commit subject also appears on the pinned side.
Subject-level parity is strong signal, not a hunk-by-hunk proof. Switching to
the plain branch would buy nothing and lose the newer-library work, so the pin
stays.

### The 5.6 base is no longer maintained, and its security pool has moved

The 5.6 manifest pins `debian:bullseye-slim` because bullseye carries OpenSSL
1.1.1w, which the `openssl11` route needs. Bullseye's Debian LTS window closed
on 2026-08-31; its `bullseye-security` index is dated 2026-09-12 and carries no
`Valid-Until`, and the image holds `OpenSSL 1.1.1w` /
`libssl1.1 1.1.1w-0+deb11u8` with no candidate above it. For CVEs published
after the freeze, the register's
[frozen-archive chapter](OS-CVE-STATUS.md#bullseye-is-a-frozen-archive-and-that-is-the-whole-answer-for-56)
is the whole answer.

`deb.debian.org` still serves bullseye main but its `bullseye-security` paths
404; the matching `archive.debian.org` paths answer 200, so plain
`apt-get update` works without `Check-Valid-Until=false`. The redirect is
applied in both build and runtime stages, so pulls of `bullseye-security`
packages inside a 5.6 image work too. The committed Dockerfile now rebuilds 5.6
from scratch; the earlier 404 failure is history, not a current limitation.

### The 5.6 base decision: archive-backed freeze (2026-10-31)

Two options were on the table: (a) keep `openssl11` and point 5.6's apt sources
at `archive.debian.org`, or (b) move to a maintained OpenSSL 3 base. (b) was
declined on the probe below; (a) was chosen. Consequences:

- **5.6 is reproducible and explicitly frozen.** Its whole base sits at bullseye's
  last refresh (`OpenSSL 1.1.1w-0+deb11u8`) and will never move again; there is no
  maintained security source for these images. `SECURITY.md`'s fifth known limit
  states this.
- **The implementation is one OS-keyed rewrite**, not a route special case: both
  apt stages test `/etc/os-release` for Debian 11 and rewrite only the
  `debian-security` line, with a `grep` assertion that fails loudly if a base
  moves its sources. It is the `bullseye-archive-security` version-branch.
- **Measured after the change** (arm64, `./build.sh 5.6 cli`): build exit 0, zero
  404s, `VERIFY-BUILD`/`VERIFY-RUNTIME` OK, smoke passed, extensions 30 PASS / 0
  FAIL, image 745 MB -- the same as the previous baseline build.
- **Residual risk:** bullseye *main* still comes from `deb.debian.org`; if that
  pool retires, 5.6 stops building until the same rewrite covers it.

### 5.6 + OpenSSL 3 probe: conclusions (2026-10-31)

The pinned tree's `ext/openssl` was compiled against `libssl-dev 3.0.22` in
`debian:bookworm-slim` with the kit's flags. Both translation units compiled;
all 335 referenced OpenSSL symbols were exported by
`libssl.so.3`/`libcrypto.so.3`; the shared object linked with zero unresolved
OpenSSL symbols. The "minimal" backport therefore makes 5.6 build and resolve
against OpenSSL 3 -- but it does not provide OpenSSL 3's provider APIs, and key
inspection still uses deprecated engine-style getters.

What this does **not** establish, and what a route change would need:

1. functional TLS (handshakes, `crypto_method` negotiation, cipher suites, security
   level) was never exercised;
2. `./configure`'s own OpenSSL probes were not run on a bookworm base;
3. the runtime closure (`libssl1.1` -> `libssl3`, curl, zip, gd, libxml2) would
   need re-verification;
4. the `>= 0x40000000L` OpenSSL 4 branches remain untested;
5. the probe was local, arm64 and ad hoc, not CI.

Nothing changed for the probe: `manifests/5.6.env` still declares
`OPENSSL_ROUTE=openssl11` and the route gate is untouched.


### Limits of this record

- One image has been built and tested *locally*: 5.6 on the `openssl11` route,
  `cli` and `fpm`, on 2026-10-31. It was arm64-only, on a host that cannot pull
  the other series' base image, and what it measured is recorded in *The 5.6 base
  decision*.
- All eight series have since built and passed their tests in CI on both
  architectures (2026-11-01), which is what the status table rests on; its legs,
  and what that chain does and does not prove, are recorded there rather than
  twice.
- This file copies no registry state. Which tags exist, and the digest each
  resolves to, is the registry's own answer, and
  [SUPPORTED.md](../SUPPORTED.md#checking-what-the-registry-serves) says how to
  read what the namespace serves today.
- What base a series builds from is the manifest's copy, generated into
  `SUPPORTED.md`; the 2026-11-03 split is recorded in
  [MAINTAINING.md](../MAINTAINING.md#trialing-a-newer-debian-release). Which base
  a *served* tag was built from is read from that image's
  `dev.php-legacy.base-image` label, and `tools/resolve-base-digest.sh --check`
  reports a pin that has moved. Whether a version read from a trial image has
  become `published-image` evidence is the register's own *Image evidence* column,
  per suite group, and nothing in this file tracks it.
- No CVE other than the two named above has been assessed for any series. A
  release decision must re-check current PHP and OS-library advisories on the
  release date.
- `PATCHSET_APPROVED=1` in a manifest records the human decision to treat this
  pinned commit as the reviewed unit. It is not a claim of per-CVE coverage, and
  it does not survive a pin change: moving `PHP_SRC_COMMIT` means a new record
  here and a fresh approval.

[backports]: https://github.com/shivammathur/php-src-backports

## Bundled third-party components

The PHP source review above does not cover the other software these images ship.
Each of these has one executable copy that owns its versions, and this file's
job is to record what a reviewer looked at and what was accepted, not to hold a
second copy of a version number. Each entry therefore names the copy that owns
its numbers and the upstream fact those numbers were measured against.

- **PECL redis, memcached and apcu** — the per-series versions, and the PHP floor
  that forces each split, are `Dockerfile`'s PECL lookup table and the comment
  above it; [MAINTAINING.md](../MAINTAINING.md#per-version-extension-sets)
  documents the same set from the build side, and `SUPPORTED.md`'s `Extensions`
  column shows what each series promises. The floors are upstream declarations,
  read from each release's own `package.xml`, which is why they live beside the
  pins they constrain rather than in a changelog summary. What this file adds is
  the review consequence: a pin old enough to run on EOL PHP may itself carry
  unfixed issues, each of the three is accepted knowingly, and a release decision
  re-reads the three advisory pages. apcu links no external library (it uses PHP's
  own allocator) and its shared-memory store is per-process, which is why the
  suite checks it with a store/fetch roundtrip and no server.
- **Composer** — the policy pin and its two phar digests are held by `build.sh`
  and `tools/gen-supported.sh`, both workflows' validate jobs compare the copies,
  and `SUPPORTED.md` renders the resulting version per series. The 1.10 branch no
  longer receives feature work, so check its advisory history before relying on it
  in a build pipeline. The installer commit and both phar digests are pinned and
  CI-warned on upstream drift.
- **Vendored `docker-php-ext-*` scripts** — pinned docker-library/php commit,
  hash-verified in CI (see `docker-php-ext/README.md`).
- **libmcrypt (5.6–7.1 images)** — present because `mcrypt` is in the core
  baseline of every series that can still build it, so the runtime stage installs
  the library that extension links; the baseline, the availability guard and the
  package names are held by the `Dockerfile` and by the `ext-runtime-libs` row of
  MAINTAINING's version-branch table, which also carries the version each
  candidate suite ships. This file records only the judgement. It is the one
  component in the image whose upstream is not merely unpinned but inactive: 2.5.8
  (2007) is the last release, the library has no AEAD modes, and PHP deprecated
  the extension in 7.1 and removed it in 7.2, which is also why the PECL
  replacement cannot reach the older series. It is accepted knowingly for one
  purpose: a legacy application that calls `mcrypt_*` has no other source for it
  on 5.6. It is not a good way to encrypt anything new, where ext openssl or ext
  sodium are baseline and no dead library is involved. On 5.6 the base is a
  freeze, so this library gets no security updates either. Removing `mcrypt` from
  the guard step's baseline takes the extension and the library out of the attack
  surface in one change; that is a reviewed `Dockerfile` edit, and worth recording
  here as a decision if it is made.
- **Base image packages** — `BUILD_PACKAGES`, `RUNTIME_PACKAGES` and the
  Dockerfile's per-route defaults. Pinning only the PHP commit while leaving
  `libssl3`/`libmemcached`/`libzip` floating re-opens the exact supply-chain hole
  this kit exists to close. The effective build list is recorded in the image at
  `/opt/php/BUILD-DEPS`; review it against the OS advisories for the chosen base
  on the release date.

## Machine-readable version status

`tools/gen-supported.sh` parses the table below (rows of the form
`| <version> | <status> |`, first match wins) to generate `SUPPORTED.md`. Keep
one row per supported version and update it as reviews complete; CI fails if
`SUPPORTED.md` drifts from this table plus the manifests.

All eight rows are at `tested-in-CI`. The backports evidence above places the
reviewed fixes inside each pinned commit, and on 2026-11-01 the CI chain built
all eight series — `cli` and `fpm`, `amd64` and `arm64`, 32 legs — with
`tests/smoke.sh` for each variant, `tests/extensions.sh` and `tests/composer.sh`
passing on the image every leg built. That is precisely the condition this file
set for the value: a real build with the extension and FPM assertions passing.
The 2026-12-24 refresh moved every pin and seven base digests, so these rows
carry the evidence of the last completed CI chain; the chain triggered by this
refresh is what re-establishes `tested-in-CI` for the new pins and bases.

What `tested-in-CI` does **not** claim, and what no row should be read as:

- **It is not a published tag.** `SUPPORTED.md`'s generated "How to read a row"
  says the consumer-facing version of this: a green row is evidence the image
  passes the project's CI build and runtime checks, which is neither an approval
  nor a claim that a tag exists.
- **The CVE hunks are still untested.** The suite exercises the extension surface
  and the FPM pool, not the bailout fix; the second and third caveats under the
  two-CVE table in *Backports patchset* own that limit.
- **It is not an approval.** Moving a row to an `approved-*` status still needs a
  named reviewer and a date on this file.

5.6's row additionally has a 2026-10-31 local arm64 build behind it, which on
its own was never enough to claim `tested-in-CI`: a local run is not a CI run,
and this vocabulary has no value meaning "built and tested locally, pending CI".
What that run measured belongs to *The 5.6 base decision*.

| Version | Status |
| --- | --- |
| 5.6 | tested-in-CI |
| 7.0 | tested-in-CI |
| 7.1 | tested-in-CI |
| 7.2 | tested-in-CI |
| 7.3 | tested-in-CI |
| 7.4 | tested-in-CI |
| 8.0 | tested-in-CI |
| 8.1 | tested-in-CI |
