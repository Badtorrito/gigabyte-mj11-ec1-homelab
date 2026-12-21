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

| What you see | Start here |
| --- | --- |
| KVM shows `Reading BMC FRU`, code `62`, then `No Signal` | [Check the jumper position](docs/first-boot/README.md#the-post-loop) |
| The BMC date jumps to 2021 during POST | [Compare the two dates in Setup](docs/first-boot/README.md#the-clock-jump) |
| MegaRAC shows `Session Expired` or the time is an hour off | [Separate the two clock changes](docs/first-boot/README.md#what-changed-after-i-set-the-clock) |
| The firmware wizard appears stuck on `Processing` | [How I checked the update state](docs/first-boot/README.md#the-extra-confirmation) |
| The NVMe adapter lights up but the drive is missing | [Check for the PCI controller](docs/second-nvme/README.md#check-for-the-controller-first) |
| A forum post says to use the second socket | [Identify the adapter first](docs/second-nvme/README.md#which-connector) |
| The BIOS speed setting changed but the SSD is still missing | [Compare the link readings](docs/second-nvme/README.md#what-i-tried-on-f09) |
| A BIOS change is pending or appears to have failed | [Check the queue and active values](docs/bios-f09/README.md#check-the-active-settings) |
| Power On reverted after POST | [Check three views of the policy](docs/bios-f09/README.md#will-the-board-start-after-a-power-cut) |
| U2_2 only offers Enabled and Disabled | [What I found in F09](docs/bios-f09/README.md#can-u2_2-run-as-two-x4-ports) |
| BIOS Verify returned an empty array | [What I could confirm](docs/bios-f09/README.md#what-verify-returned) |
| POST stops before the UEFI shell can start | [When F09 can load defaults](docs/bios-f09/README.md#if-post-never-finishes) |
| The board boots after a reset, but some settings have changed | [Three checks after POST](docs/bios-f09/README.md#what-i-would-check-after-post) |
| The rear fan spins but IPMI shows `No Reading` | [Check the sensor name](docs/fan-control/README.md#1-identify-the-sensor) |
| The CPU fan reaches 3000 RPM after a map change | [Failed test and rollback](docs/fan-control/README.md#first-test) |
| The monitoring graph is blank | [Check the sensor ID](docs/fan-control/README.md#monitoring) |
| The fan stays fast after restoring a profile | [Compare the two trials](docs/fan-control/README.md#temperature-rules) |
| MemTest86 shows `Errors: 0` alongside ECC messages | [Check both counters](docs/memory-ecc/README.md#two-counters-to-watch) |
| ECC errors appear at 2400 MT/s | [How I tested 2133 MT/s on F09](docs/memory-ecc/README.md#how-i-tested-2133-mts) |
| An ECC event names an empty slot | [Compare the physical slot and inventory](docs/hardware-monitoring/README.md#when-the-slot-looks-wrong) |
| The SEL percentage looks too low | [Check allocation units](docs/hardware-monitoring/README.md#calculate-sel-usage) |
| An old ECC alert appears during a new test | [Compare the two timestamps](docs/hardware-monitoring/README.md#is-this-a-new-error) |
| Sensor readings disappear or Redfish times out | [Check power and request timing](docs/hardware-monitoring/README.md#when-a-reading-disappears) |

## Acknowledgements

Thank you, [Gizmo_Ger](https://www.hardwareluxx.de/community/threads/gigabyte-mj11-ec1-nas-server.1345281/page-61#post-31229844). Your comment about the product name gave me a place to start. Seeing `G431-MM0-OT` next to `MJ11-EC1-OT` finally made me wonder which fan map my controller was using.

[Earlier work and an open question about SYS_FAN2](docs/fan-control/README.md#thanks-and-follow-up)
