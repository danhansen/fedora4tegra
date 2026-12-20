[Home](../README.md) / [Release procedure](../RELEASING.md) / Record template

# fedora4tegra release record

Copy this template into the private evidence store for each candidate.
Start at **Hold**. Replace the placeholders and add one row per supported
combination or test. Keep failures and subsequent attempts. Use full commit
IDs and SHA-256 digests, UTC timestamps and durable references to the raw
evidence. Mark a missing check as pending or explain why it does not apply.

Keep the completed record outside the candidate commit. Publish a sanitized
summary only. Exclude private keys, credentials, seeds, host identifiers
and restricted payloads from public records.

## Decision

| Field | Value |
|---|---|
| Candidate or release name | |
| Decision | **Hold** / approve specified scope / withdraw |
| Maintainer and decision time | |
| Previous release and upgrade path | |
| Intended clients and distribution channel | |
| Changes and user-visible effects | |
| Known limitations, excluded combinations and unresolved risks | |
| Rollback owner, trigger and support window | |

## 1. Source selection

| Item | Identity or evidence |
|---|---|
| Parent commit, previous parent and reviewed diff | |
| Gitlink inventory and `check-pins` output | |
| Integration commit and `source-git.lock.json` SHA-256 | |
| Build controller commit and tool image IDs | |
| Fedora SRPM, SHA-256, signer and local build ID | |
| Driver bases, selected tips, RM and local platform commit | |
| Board sources, prepared DTS SHA-256 and DTB references | |
| Vendor locks, support packages and unchanged donor reviews | |
| Source and packaging reviews, rebase decisions and outstanding gaps | |
| Durable component refs, source tag and clone or restore check | |

## 2. Build and snapshot

| Item | Identity or evidence |
|---|---|
| Command, builder architecture, Mock configs and build flags | |
| `state.json` and `build-receipt.json` or individual package records, logs and hashes | |
| Expected kernel release and metapackage version-release | |
| Source RPMs, prepared inputs, module and installed header checks | |
| Binary inventory, including reused dependencies and original receipts | |
| Snapshot name, frozen path and `SHA256SUMS` SHA-256 | |
| `repomd.xml` SHA-256, release fingerprint and public bundle SHA-256 | |
| `repo-check` result and selected repo configuration RPM | |
| Redistribution decision, notices and matching source for each destination | |

Attach or link the package inventory. Include name, epoch, version, release,
architecture, SHA-256, source RPM, signer, producing build and whether each
file was rebuilt or reused.

## 3. Deployment matrix

Use a separate row for each module SKU, carrier, firmware, boot medium and
profile. Record **pending**, **pass**, **fail** or **excluded** explicitly.

| `TEGRA_BOARD`, module and carrier | Firmware and boot path | Profile and extras | Image SHA-256 or upgrade baseline | Fresh boot | Upgrade | Recovery | Decision |
|---|---|---|---|---|---|---|---|
| `xavier-nx`, P3509 + P3668-0000 | | | | Pending | Pending | Pending | Hold |
| `xavier-nx`, P3509 + P3668-0001 | | | | Pending | Pending | Pending | Hold |
| `agx-xavier`, P2972-0000 | | | | Pending | Pending | Pending | Hold |

For each row attach the KIWI description ID, `deployment-inputs.json`,
`image-check.json`, export checksum, provisioning and access policy,
installed package inventory, loader and boot entry identity, kernel,
initramfs, DTB, command line and live-tree comparison. For an upgrade,
include the original image hash and exact transaction delta.

## 4. Test evidence

| Claim and configuration | New or reused evidence | Reproducer, test or run ID | Result and counts | Raw evidence and gaps |
|---|---|---|---|---|
| Source, packaging and board checks | | | Pending | |
| Signed fresh install and previous-release upgrade | | | Pending | |
| Missing, stale or incomplete feed and higher stock kernel | | | Pending | |
| Cold boot, warm reboot, access, loaded providers and live DT | | | Pending | |
| Cooling, fan ownership, thermal protection and recovery | | | Pending | |
| Advertised compute, management and network functions | | | Pending | |
| Change-specific regression and failure recovery | | | Pending | |
| Working fallback and restored client | | | Pending | |

For tmt include the reviewed plan revision, selected test names, expected
identities, scope, raw output and any incomplete cases. Explain why prior
results still apply to unchanged inputs. Record management state before
and after mutating trials. List untested claims separately.

## 5. Promotion and rollback log

| Action | UTC time and operator | Expected identity | Observed result and evidence |
|---|---|---|---|
| Previous trusted snapshot, digest and key retained | | | |
| Previous working OS and firmware recovery route confirmed | | | |
| Release scope reviewed and decision recorded | | | |
| Channel switched and manifest reverified | | | |
| Client refresh, cache and transaction checks | | | |
| Source tag and release notes, if published | | | |
| Rollback or withdrawal, if needed | | | |

Keep the previous trust bundle, immutable snapshot, source references,
boot artifacts and recovery instructions available for the stated window.
Record where the next build can find the verified baseline.
