![MJ11-EC1 · My homelab handbook. Four drive plates above three front fans.](assets/mj11-banner.png)

# Gigabyte MJ11-EC1 homelab

**MJ11-EC1-OT** · AMD EPYC Embedded 3151 · BIOS F09 · BMC 12.61.43

When I put this NAS together, I could see the rear fan spinning, but the board reported no speed. The second NVMe adapter lit up, yet Linux couldn't see the drive. I wrote down what I could verify on my board so the next owner can start with the clues that helped me.

[Find your symptom](#find-your-symptom) · [Community credits](#acknowledgements)

## [01 · Building the NAS](docs/building-the-nas/README.md)

Three views inside my 4U R-CASE 6. The onboard KIOXIA worked. **The second NVMe is still an open question.** I tested the same card and drive in another computer.

[Front panel](docs/building-the-nas/README.md#the-front-panel) · [Parts and layout](docs/building-the-nas/README.md#inside-the-case) · [Second NVMe layout](docs/building-the-nas/README.md#the-second-nvme)

<a name="01--getting-sys_fan1-readings-and-fan-control"></a>

## [02 · Fan monitoring and control](docs/fan-control/README.md)

**I verified rear fan control at low load.** The onboard sensor is `SYS_FAN1` (185). My first map also drove the CPU fan to 3000 RPM at idle. Read the [test limits](docs/fan-control/README.md#limits) before trying a change.

[Channel map](docs/fan-control/README.md#channel-map) · [Fan curves](docs/fan-control/README.md#the-two-rules-i-kept) · [Response chart](docs/fan-control/README.md#measured-response) · [333 Redfish samples](docs/fan-control/measurements.csv)

## [03 · First boot and the BMC clock](docs/first-boot/README.md)

**The POST loop stopped when I put `CLR_CMOS` back on pins 1–2.** The clock still jumped to 2021. I traced 106 clock changes in the event log, corrected the host clock and later updated MegaRAC from 12.49.06 to 12.61.43.

[POST loop](docs/first-boot/README.md#the-post-loop) · [Reading the event log](docs/first-boot/README.md#read-the-records-in-sequence) · [Firmware update](docs/first-boot/README.md#the-extra-confirmation)

## [04 · Memory compatibility and ECC errors](docs/memory-ecc/README.md)

**MemTest86 showed zero data errors while ECC events filled the log.** I got one clean pass with a 32 GB SK hynix RDIMM in B1 at 2133 MT/s. Here is how I changed the clock and checked for new errors.

[What to check](docs/memory-ecc/README.md#two-counters-to-watch) · [F09 settings](docs/memory-ecc/README.md#how-i-tested-2133-mts) · [Test results](docs/memory-ecc/README.md#what-changed) · [If errors return](docs/memory-ecc/README.md#if-errors-return)

## [05 · Second NVMe, SlimSAS and PCIe](docs/second-nvme/README.md)

**One card, two computers, the same red LED.** The Samsung 980 appeared only in the direct PCIe slot. Here is how I traced the missing controller on the MJ11 and what I still need to test.

[Two paths](docs/second-nvme/README.md#the-same-card-in-two-computers) · [Linux checks](docs/second-nvme/README.md#check-for-the-controller-first) · [Connectors](docs/second-nvme/README.md#which-connector) · [Test results](docs/second-nvme/README.md#what-i-tried-on-f09)

## [06 · BIOS F09 and firmware limits](docs/bios-f09/README.md)

**What if the board hangs before I can undo a BIOS change?** I traced when F09 can load factory defaults, compared them with my saved settings and tested a rollback on copies in memory.

[Active settings](docs/bios-f09/README.md#check-the-active-settings) · [Power On](docs/bios-f09/README.md#will-the-board-start-after-a-power-cut) · [Bifurcation](docs/bios-f09/README.md#can-u2_2-run-as-two-x4-ports) · [Verify](docs/bios-f09/README.md#what-verify-returned) · [UEFI shell](docs/bios-f09/README.md#can-the-uefi-shell-change-setup) · [Rollback test](docs/bios-f09/README.md#what-i-could-restore-in-memory) · [Recovery](docs/bios-f09/README.md#if-post-never-finishes)

## [07 · Hardware monitoring, IPMI and Redfish](docs/hardware-monitoring/README.md)

**Redfish reported a maximum of 150 records. My BMC had room for 1,022.** I used the IPMI allocation fields to correct the graph and checked event times before blaming a new memory test.

[Read the SEL](docs/hardware-monitoring/README.md#read-the-log) · [Calculate usage](docs/hardware-monitoring/README.md#calculate-sel-usage) · [Event times](docs/hardware-monitoring/README.md#is-this-a-new-error) · [Missing readings](docs/hardware-monitoring/README.md#when-a-reading-disappears)

## Find your symptom

**Verified** means I checked the specific result on this board. **Workaround** means the symptom eased but the cause is unresolved. **Check** points to a diagnostic procedure. **Open** means I haven't confirmed a fix.

Start with the read-only checks. Save the original settings and logs privately before a change. Check the warnings in the linked section before running a command that writes a setting or restarts the controller.

[Start-up and time](#start-up-and-time) · [Fans and cooling](#fans-and-cooling) · [Memory and ECC](#memory-and-ecc) · [NVMe and PCIe](#nvme-and-pcie) · [BIOS and recovery](#bios-and-recovery) · [Logs and monitoring](#logs-and-monitoring)

### Start-up and time

| What you see | Start here | Result |
| --- | --- | --- |
| KVM shows `Reading BMC FRU`, `62`, then `No Signal` | [Check the jumper position](docs/first-boot/README.md#the-post-loop) | Verified |
| POST still loops with the jumper in its normal position | [Separate video loss from a failed boot](docs/first-boot/README.md#if-the-loop-continues) | Check |
| The BMC date jumps to 2021 during POST | [Correct the host RTC and recheck POST](docs/first-boot/README.md#correct-the-clock-that-jumps) | Verified |
| The controller clock is an hour off | [Compare UTC, zone and NTP](docs/first-boot/README.md#one-hour-offset-or-session-expired) | Verified |
| MegaRAC shows `Session Expired` | [Check clock stability and session timeout](docs/first-boot/README.md#one-hour-offset-or-session-expired) | Open |
| BMC update stalls on `Processing` | [Identify the stage before confirming](docs/first-boot/README.md#the-extra-confirmation) | Verified |

### Fans and cooling

| What you see | Start here | Result |
| --- | --- | --- |
| Rear fan spins but IPMI shows `No Reading` | [Distinguish a missing record from missing RPM](docs/fan-control/README.md#1-identify-the-sensor) | Verified |
| `SYS_FAN2` exists but reports no speed | [Test the fan and header separately](docs/fan-control/README.md#when-the-sensor-exists-but-has-no-rpm) | Open |
| CPU fan reaches 3000 RPM after a map change | [Check the overlay and rollback criteria](docs/fan-control/README.md#undoing-the-tach-only-test) | Verified |
| RPM is visible locally but the graph is blank | [Check the filter and series binding](docs/fan-control/README.md#monitoring) | Verified |
| Fan stays fast after restoring a profile | [Check active rules for the rear fan](docs/fan-control/README.md#when-the-rear-fan-stays-fast) | Verified |

### Memory and ECC

| What you see | Start here | Result |
| --- | --- | --- |
| MemTest86 shows `Errors: 0` alongside ECC events | [Check both counters and the SEL](docs/memory-ecc/README.md#two-counters-to-watch) | Check |
| ECC errors appear at 2400 MT/s | [Compare at 2133 MT/s with ECC enabled](docs/memory-ecc/README.md#how-i-tested-2133-mts) | Workaround |
| MemTest86 freezes or the pass is incomplete | [Decide when to stop the run](docs/memory-ecc/README.md#deciding-whether-a-run-passed) | Check |
| Errors return after lowering the speed | [Change one variable per test](docs/memory-ecc/README.md#isolate-a-module-or-slot) | Check |
| An ECC event names an empty slot | [Compare physical and reported slots](docs/hardware-monitoring/README.md#when-the-slot-looks-wrong) | Check |

### NVMe and PCIe

| What you see | Start here | Result |
| --- | --- | --- |
| The adapter lights up but the second NVMe is missing | [Check whether PCI sees the controller](docs/second-nvme/README.md#check-for-the-controller-first) | Open |
| Only the onboard controller appears | [Check one part of the path at a time](docs/second-nvme/README.md#when-the-controller-is-missing) | Check |
| PCI sees the second controller but `lsblk` shows no disk | [Check driver, log and namespaces](docs/second-nvme/README.md#when-pci-sees-the-controller-but-linux-shows-no-disk) | Check |
| A forum post says to use the second socket | [Identify the adapter first](docs/second-nvme/README.md#which-connector) | Check |
| The BIOS speed setting changed but the SSD is missing | [Check the negotiated link and undo the trial](docs/second-nvme/README.md#if-forcing-gen2-made-no-difference) | Open |

### BIOS and recovery

| What you see | Start here | Result |
| --- | --- | --- |
| A BIOS change is pending or appears to have failed | [Compare the queue and active values](docs/bios-f09/README.md#after-a-timeout-or-a-pending-change) | Check |
| `Power On` reverted after POST | [Restore the policy and verify all three views](docs/bios-f09/README.md#will-the-board-start-after-a-power-cut) | Verified |
| BIOS says `Power On` but IPMI says `always-off` | [Reconcile the BMC policy](docs/bios-f09/README.md#bios-says-power-on-but-the-bmc-says-always-off) | Verified |
| `U2_2` offers only Enabled and Disabled | [Check the lane requirements](docs/bios-f09/README.md#can-u2_2-run-as-two-x4-ports) | Open |
| BIOS Verify returns an empty array | [Distinguish verification from a write](docs/bios-f09/README.md#what-verify-returned) | Check |
| BMC lists the UEFI shell but it may not start | [Check the limits of this boot target](docs/bios-f09/README.md#can-the-uefi-shell-change-setup) | Open |
| POST stops before the UEFI shell can start | [Check which recovery options remain](docs/bios-f09/README.md#if-post-never-finishes) | Open |
| The board boots after a reset but settings changed | [Recheck settings, power and disks](docs/bios-f09/README.md#what-i-would-check-after-post) | Check |

### Logs and monitoring

| What you see | Start here | Result |
| --- | --- | --- |
| I cannot read the SEL remotely | [Compare remote and local access](docs/hardware-monitoring/README.md#read-the-log) | Check |
| The SEL percentage looks too low | [Use the allocation fields](docs/hardware-monitoring/README.md#calculate-sel-usage) | Verified |
| The SEL count stays fixed as new events arrive | [Check for wraparound](docs/hardware-monitoring/README.md#when-the-log-fills-up) | Check |
| An old ECC alert appears during a new test | [Compare the timestamps and boot interval](docs/hardware-monitoring/README.md#is-this-a-new-error) | Check |
| Temperature readings disappear with the host off | [Recheck after POST](docs/hardware-monitoring/README.md#a-sensor-is-absent-with-the-host-off) | Check |
| Redfish times out intermittently | [Compare individual reads with a burst](docs/hardware-monitoring/README.md#a-request-times-out) | Check |
| Several Redfish resources stop responding | [Check prerequisites for BMC recovery](docs/hardware-monitoring/README.md#when-redfish-stayed-unresponsive) | Workaround |

## Acknowledgements

Thank you, [Gizmo_Ger](https://www.hardwareluxx.de/community/threads/gigabyte-mj11-ec1-nas-server.1345281/page-61#post-31229844). Your comment about the product name gave me a place to start. Seeing `G431-MM0-OT` next to `MJ11-EC1-OT` finally made me wonder which fan map my controller was using.

[Earlier work and an open question about SYS_FAN2](docs/fan-control/README.md#thanks-and-follow-up)
