# HenoclesOne storage, backup and UPS — design note

> **Issue:** vergil-project/.github#2178
>
> **Decided:** 2026-12-14, in a brainstorm with the owner, who approved the parts list, then
> revised the same day after a pushback review (see [Pushback decisions](#pushback-decisions)).
>
> **What this is:** the storage, backup and power design for HenoclesOne, the Mac Studio
> arriving around late January 2027, and the purchases it needs before then.

## Intent

HenoclesOne is an M5 Ultra Mac Studio with 256 GB of memory and a 4 TB internal disk. It
will host the home enterprise's VMs that hold durable data: the `services` VM (Forgejo and
Postgres, epic 1996) and an observability VM that watches both the software factory and the
home network.

The VMs' data disks start on the internal disk, under FileVault, as epic 1996 builds them on
the MacBook Pro. Mirrored external drives are the planned extension, bought when the
observability stack's capacity forecasts call for them, not before.

The bar is near-enterprise reliability within a consumer-model Mac, spending only what is
needed now. The one firm rule: the machine never runs without a Time Machine backup. When
external drives are added, they get first claim on the Studio's ports; monitors make do with
what is left, and the Studio may run headless.

## Goals, non-goals and requirements

- **Goals:** one large encrypted backup drive covering the internal disk and the VM
  snapshots; a UPS that lets the Mac stop its VMs and shut down cleanly; both bought before
  the Studio arrives. A ready design for mirrored external storage, to buy later.
- **Non-goals:** surviving the loss of the site. Off-site backup is a long-term requirement,
  recorded as #2176, not part of this purchase. The home network's own UPS belongs to the
  home-network planning. Unattended recovery after a long outage (see
  [Recovery after an outage](#recovery-after-an-outage)).
- **Encryption:** every volume that holds VM data or VM snapshots is APFS Encrypted: the
  internal disk (FileVault), the backup drive's snapshots volume, and `ext-a` and `ext-b` when
  added. Unencrypted is never acceptable. Encryption in APFS is per volume, so each volume is
  checked on its own.
- **Capacity planning** comes from the observability stack watching its own disk growth, not
  from up-front certainty. Its forecasts decide when to buy the external drives.

## What we measured and estimated

Labels: **data** is what a measurement or source says; **judgment** is reasoning on top of
it.

| Item | Figure | Label |
|---|---|---|
| Git data, the seven GitHub orgs the tooling can reach | about 1 GB (vergil-tooling 670 MB of it) | data, `vrg-gh repo list --json diskUsage`, 2026-12-14 |
| Release assets, same orgs | about 7.9 GB: vergil-tooling 6.3 GB over 501 releases, vergil-python 1.4 GB | data, `vrg-gh release view --json assets`, 2026-12-14 |
| Forgejo first year, with CI logs, artifacts and packages | 10–50 GB; 100 GB or more if CI pushes container images | judgment |
| Observability, moderate retention | about 12–24 GB | judgment, from the rates below |
| Observability, full firewall logging and Zeek | about 75–150 GB | judgment |

The `baldwinsung` and `dmorel69` accounts were not reachable and are not counted. CI
artifacts, logs and package storage were not visible to the tooling.

The observability estimate rests on Prometheus's 1–2 bytes per sample and its sizing formula
(<https://prometheus.io/docs/prometheus/latest/storage/>) and on Loki's 5–10× log compression
(<https://grafana.com/docs/loki/latest/configure/bp-configure/>). Metrics are a small share;
intrusion-detection and flow data drive the size. Measure one real day before trusting any
of it.

**Conclusion (judgment):** the VMs' durable data stays well under 1 TB for the next couple of
years, so it fits on the 4 TB internal disk.

## Approaches considered

**Where the VM data lives first.** Two options were weighed:

- **External mirror now** (`ext-a`, about $2,267). It protects against one external drive
  failing with no data loss and no downtime, and keeps 24/7 VM writes off the internal disk.
- **Internal disk now, external later** (chosen). Space is no reason for external drives yet.
  The Mac itself stays the single point of failure either way. Losing the internal disk costs
  at most a day of data, restored from the latest verified snapshot, onto the MacBook Pro if
  need be, which is epic 1996's travel path. At the write rates estimated, a few GB a day,
  wear on the internal disk is negligible (judgment).

**How to house the external drives, when bought.** The fast tier is two mirrored pairs of
4 TB drives:

| | A. One 4-bay enclosure | B. Four single-drive enclosures |
|---|---|---|
| Hardware | OWC Express 4M2 Ultra | 4× OWC Express 1M2 80G |
| Failure | the enclosure, its power supply or its cable takes down both pairs | each mirror's halves sit in separate boxes |
| Speed | about 2 GB/s per slot | about 6 GB/s per drive |
| 24/7 use | fan-cooled, mains-powered, 2-year warranty | fanless, bus-powered |
| Ports | one | four |

**Chosen: B.** One shared enclosure undercuts the reason for mirroring. Mirroring inside each
VM (Linux `mdadm`) was ruled out: it breaks the model of generic volumes that many things use.
Sources: <https://www.macworld.com/article/3135116/owc-express-4m2-ultra-review-fast-and-handsome-80gbps-nvme-raid.html>,
<https://www.owc.com/solutions/express-1m2-80g>.

Mirrored 4 TB pairs were chosen over single 8 TB drives: 4 TB drives cost much less per TB,
and mirroring meets the reliability bar.

## The design

### Phase 1: internal disk

- The `services` VM's and the observability VM's data disks live on the internal disk, each in
  its own disk image (#2177), under FileVault.
- Time Machine excludes the live data disks, as epic 1996 requires; the VMs are protected by
  their verified snapshots (see [Backup drive](#backup-drive)).

### Planned extension: `ext-a` and `ext-b`

Bought when the observability stack's capacity or performance forecasts call for it; until
then, nothing here is bought.

- Two mirrored pairs, each a macOS volume with a generic name, `ext-a` and `ext-b`, bought one
  pair at a time:
  - **First pair, `ext-a`:** the VMs' data disks move to it from the internal disk: stop each
    VM, copy its disk image, point Lima at the new location. Until the second pair, both VMs
    share one mirrored device, so losing all of `ext-a` takes down the forge and the
    monitoring that would warn of it together; that is an accepted risk.
  - **Second pair, `ext-b`:** the observability VM's disk image moves to it the same way.
    Other durable data can use either volume.
- Both volumes are APFS Encrypted. SoftRAID supports encrypted APFS volumes: the SoftRAID
  volume is erased as APFS (Encrypted) in Disk Utility
  (<https://software.owc.com/knowledge-base/does-softraid-support-encrypted-volumes/>). No
  source was found that tests this on a mirror specifically, so check it when built.
- Each pair mixes one Samsung 990 Pro 4 TB and one WD SN850X 4 TB, so one firmware bug or bad
  batch cannot take both halves (judgment; failures cluster in time:
  <https://www.usenix.org/conference/fast21/presentation/han>). Both are TLC with their own
  DRAM, rated 2,400 TB written, with 5-year warranties, and neither uses the Phison E26
  controller, which disconnected under load on a Mac in Macworld's test. Re-check models and
  prices when buying.
- Bigger drives would not be faster: Thunderbolt 5 caps an external drive at about 6–7 GB/s,
  so any good Gen4 drive saturates it (<https://www.owc.com/blog/can-usb4-v2-and-thunderbolt-5-enclosures-deliver-pcie-gen5-speeds>).
- Bare drives, no heatsinks: the enclosure does not take them.
- Update the 990 Pro's firmware before use; an earlier version wore down drive health
  (<https://www.tomshardware.com/news/samsung-990-pro-firmware-update-released-ssd-health>).
- Mirrors run under SoftRAID, for its alerts when a mirror degrades; macOS's built-in mirror
  warns weakly (judgment). Since macOS 13.3, SoftRAID installs without lowering the Mac's
  security settings
  (<https://software.owc.com/knowledge-base/step-by-step-instructions-for-changing-the-security-settings-for-a-mac-with-apple-silicon/>).
- Check TRIM and SMART over the enclosure once installed; nobody has verified them on the
  80G model.
- The drives (two per pair) plug straight into the Studio's own Thunderbolt 5 ports, never
  through a dock: macOS disconnect reports come mostly through docks
  (<https://mjtsai.com/blog/2026/07/08/disk-not-ejected-properly/>). The M5 Ultra has six
  Thunderbolt 5 ports and HDMI, and supports eight displays
  (<https://www.apple.com/mac-studio/specs/>). The CalDigit TS5 and the monitors use what is
  left.

### Backup drive

- One LaCie d2 Professional 24 TB (a CMR IronWolf Pro inside), with two APFS volumes sharing
  its space: a **Time Machine** volume, encrypted by Time Machine, and a **snapshots**
  volume, created as APFS (Encrypted). Each volume's encryption is set and checked on its own.
- Time Machine backs up the internal disk, and the `ext-*` volumes once added; it excludes
  external drives by default, so they are added by hand
  (<https://eclecticlight.co/2025/05/02/what-isnt-backed-up/>). The live VM data disks stay
  excluded, as epic 1996 requires.
- The VM snapshots go on the snapshots volume, outside Time Machine, with retention managed by
  the snapshot tooling (#2174). Sending them through Time Machine would add each full snapshot
  file to the backup daily and never age it out: about 36 TB a year at 100 GB per snapshot
  (judgment from <https://eclecticlight.co/2020/03/02/time-machine-15-large-files-including-vms/>).
  Epic 1996 completes as planned on the MacBook Pro; this change is made when the services
  host moves to HenoclesOne.
- 24 TB is ample (judgment): Time Machine holds about 4 TB of internal disk, plus the `ext-*`
  volumes later, and the snapshots volume holds 7 snapshots per VM, roughly 1–3 TB.
- CMR, not SMR: large sustained writes are where SMR drives slow down
  (<https://www.seagate.com/products/cmr-smr-list/>).
- A mirror is not a backup. A second backup drive, rotated by Time Machine, is the later route
  to an off-site copy (<https://support.apple.com/guide/mac-help/mh40739/mac>; #2176).

### UPS

- One CyberPower CP1500PFCLCD: 1500 VA / 1000 W, pure sine wave, about 10 minutes at 500 W
  and much longer at the expected load (judgment), 3-year warranty including the battery
  (<https://www.microcenter.com/quickview/353897/cyberpower-systems-pfc-sinewave-series-ups-(cp1500pfclcd)>).
  Simulated sine can trip active-PFC power supplies on switchover
  (<https://www.cyberpowersystems.com/glossary/active-pfc-compatibility/>).
- Battery-backed: the Mac, the backup drive, the TS5, and every drive enclosure once added.
  Monitors go on the surge-only outlets (judgment: shutdown is automatic, so no screen is
  needed during an outage).
- Load (data and judgment): the M5 Ultra draws 9 W idle and 385 W at most
  (<https://support.apple.com/en-us/102027>); with the dock and backup drive, about 75 W
  typical and about 410 W worst case.
- On low battery, Network UPS Tools stops each VM with `limactl stop`, then shuts macOS down,
  with the native macOS UPS shutdown as a later backstop (#2175). Lima attaches VM disks in
  Apple's best-effort sync mode, so a power cut can lose Postgres commits; the UPS is what
  stands in front of that. Automated shutdown is the priority, because it protects the data.
- Before relying on it, test that macOS shows the UPS's shutdown options and that the Network
  UPS Tools script runs; one report has a Mac Studio seeing an APC Smart-UPS without showing
  them (<https://discussions-jp-prz.apple.com/thread/256135180>).
- Prove the shutdown once by pulling the plug.

### Recovery after an outage

Recovery after an outage longer than the battery is manual, and works only when the owner is
home. This is an accepted limitation: remote access would mean opening the home firewall,
which is not wanted now. FileVault stays on, so the Mac waits for its password at startup.

1. Power returns, and the Mac is switched on (or starts by itself, if set to start after a
   power failure).
2. The owner unlocks FileVault and logs in.
3. The owner starts the VMs.

## Parts list

Prices are snapshots from 2026-12-14; storage prices moved sharply in 2026, so re-check before
buying.

**Phase 1, bought now:**

| Part | Qty | Unit price | Total |
|---|---|---|---|
| LaCie d2 Professional 24 TB | 1 | $730.99 | $730.99 |
| CyberPower CP1500PFCLCD | 1 | $239.99 | $239.99 |
| **Phase 1 total** | | | **$970.98** |

**Planned extension, first pair (`ext-a`), bought when forecasts call for it:**

| Part | Qty | Unit price | Total |
|---|---|---|---|
| Samsung 990 Pro 4 TB | 1 | $699.99 | $699.99 |
| WD SN850X 4 TB | 1 | $978.99 | $978.99 |
| OWC Express 1M2 80G enclosure | 2 | $219.00 | $438.00 |
| SoftRAID 9 Premium (then $79.99 a year) | 1 | $149.99 | $149.99 |
| **First pair total** | | | **$2,266.97** |

**Planned extension, second pair (`ext-b`), bought later still:**

| Part | Qty | Unit price | Total |
|---|---|---|---|
| Samsung 990 Pro 4 TB | 1 | $699.99 | $699.99 |
| WD SN850X 4 TB | 1 | $978.99 | $978.99 |
| OWC Express 1M2 80G enclosure | 2 | $219.00 | $438.00 |
| **Second pair total** | | | **$2,116.98** |

Price sources: <https://nasdrives.ca/market/4tb-nvme-price-history/>,
<https://www.bestbuy.com/product/owc-express-1m2-80gb-s-external-portable-nvme-ssd-aluminum-heat-sink-enclosure-only-usb4-usb-c/J3GW9LT35Y>,
<https://www.owc.com/news/other-world-computing-launches-owc-softraid-9-raid-6-protection-for-mac-and-windows>,
<https://www.newegg.com/p/2WA-000W-007C1>,
<https://www.microcenter.com/quickview/353897/cyberpower-systems-pfc-sinewave-series-ups-(cp1500pfclcd)>.

A cost lever left open for the extension: 2 TB drives would still give 4× headroom at much
lower cost, with half the endurance.

## Pushback decisions

A pushback review on 2026-12-14 changed the plan:

1. **External drives deferred.** Phase 1 buys only the backup drive and the UPS; the VMs start
   on the internal disk, and the external mirrors stay as the planned extension.
2. **Encryption made explicit.** Every volume holding VM data or snapshots is APFS Encrypted,
   checked per volume.
3. **Manual recovery accepted.** Recovery after a long outage is manual and home-only;
   FileVault stays on.
4. **A cheaper UPS.** The CyberPower CP1500PFCLCD replaces the APC SMT1500C ($736.99): the
   load is light and the shutdown short, so the extra runtime is not needed.

Phase 1 fell from $3,734.95 to $970.98.

## Follow-ups

- #2174: VM snapshots on their own encrypted volume, outside Time Machine, at the move to
  HenoclesOne.
- #2175: Lima disk sync mode and UPS-driven VM shutdown.
- #2176: off-site backup as a long-term requirement.
- #2177: a separate observability VM with its own data disk.

## Left to the builder

- The exact APFS volume quotas or reserves on the backup drive.
- How Lima handles data disks stored outside its default folder, when the external drives are
  added.
- The monitor layout, given the ports the drives leave.
- The SoftRAID and Time Machine settings, and the UPS shutdown thresholds.
