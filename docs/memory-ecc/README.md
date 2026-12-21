[← Handbook](../../README.md) · [Find your symptom](../../README.md#find-your-symptom)

# 04 · Memory compatibility and ECC errors

**MemTest86 showed `Errors: 0` while ECC messages filled the screen.** With one 32 GB SK hynix RDIMM in B1, I got one clean pass after lowering the speed from 2400 to 2133 MT/s. That made 2133 MT/s a useful workaround on my board. The cause remains open.

**Main test 15 December 2026** · MJ11-EC1-OT · BIOS F09 · MegaRAC 12.61.43 · MemTest86 11.6 Free

[Check the errors](#two-counters-to-watch) · [Try 2133 MT/s](#how-i-tested-2133-mts) · [Compare results](#what-changed) · [If errors return](#if-errors-return)

## Two counters to watch

I almost blamed the first 32 GB module. Then a second one from another manufacturer produced the same symptom at 2400 MT/s.

The memory controller can correct a bit before MemTest86 reads the data back. The test can then see the value it wrote and still report a correction. [PassMark documents separate handling of corrected ECC events](https://www.memtest86.com/tech_configuring-memtest.html) under `FAILECCERR`.

1. Check both the data error count and the ECC messages on the test screen. Record the module, physical slot, speed and pass number.
2. Save the BMC System Event Log (SEL) privately. Write down its last record ID before each run. You can run [two read-only IPMI commands](../hardware-monitoring/README.md#read-the-log) from another machine while MemTest86 runs.
3. Check for **new** `Correctable ECC` and `Uncorrectable ECC` entries. A full log can keep reporting the same count while new errors replace old ones.

In one extract from the SK hynix run at 2400 MT/s I counted **226 correctable** records (`002C–010D`) followed by **329 uncorrectable** records (`010E–0256`). The log was still growing. These counts describe the saved window. The counts alone can't tell me how many memory cells were affected.

> [!WARNING]
> If you see uncorrectable errors, a freeze or repeated corrections, keep the machine out of service while you investigate. Save the evidence before resetting anything. Shut down and disconnect all power feeds before touching a DIMM.

## How I tested 2133 MT/s

I tested one SK hynix `HMA84GR7AFR4N-UH` in `DIMM_P0_B1`. The [GIGABYTE G431-MM0 manual, pages 25–26](https://download.gigabyte.com/FileList/Manual/server_manual_e_G431-MM0_v1.0.pdf?v=ddad7dd839c15d10e97a45a994b654e0#page=25) shows the slot layout and specifies the slot ending in `1` first in each channel. Its table lists 2400 MT/s for one dual-rank DIMM in a channel. I used 2133 as a diagnostic step on this board.

**Before changing anything**, record the active settings and check for pending changes. Plan for a restart and make sure you can restore the original settings if memory training fails. Keep the same DIMM in the same slot for the first comparison. A setting that prevents POST may also keep you out of Setup.

On Hardwareluxx, [\_Dejan\_ shared the menu path in post #1608](https://www.hardwareluxx.de/community/threads/gigabyte-mj11-ec1-nas-server.1345281/page-54#post-30911201) for a different memory configuration. In Setup, look under **Advanced → AMD CBS → UMC → DDR4 → DRAM Timing**. I used Redfish on F09 and verified the following field names there. If your firmware offers different choices, stop and check its documentation.

| F09 field | Starting value | My test |
| --- | --- | --- |
| Overclock (`Rome0088`) | Auto | Enabled |
| Memory Clock Speed (`Rome0089`) | Auto | 1067MHz |
| DRAM ECC Enable (`Rome0137`) | Enabled | Left enabled |

1. On a matching F09 setup, choose `Overclock = Enabled` and `Memory Clock Speed = 1067MHz`. Those were my only two changes. I left voltages and timings alone.
2. Review the changes, save and restart into MemTest86. With [GIGABYTE Redfish](https://download.gigabyte.com/FileList/Manual/server_manual_redfish_v1.8.0.pdf?v=9e9a4b10b306d00d59b54b335a0e3678#page=66), I checked the pending values under `/redfish/v1/Systems/Self/Bios/SD` before starting the host and the active values under `/redfish/v1/Systems/Self/Bios` after POST.
3. Confirm ECC is still enabled and check the actual speed. MemTest86 showed **2134 MT/s** and Redfish reported **2133 MT/s**. The BIOS field is a clock in MHz. DDR transfers data twice per clock.
4. Run the planned passes and compare the SEL after each one. Check the [event time](../hardware-monitoring/README.md#is-this-a-new-error) before counting an alert against this run.

### Deciding whether a run passed

- **Stop on a new uncorrectable event, data error or freeze.** Repeated corrections also ruled out a clean run for me. Save the screen and SEL. Keep the machine out of service. An incomplete pass with no visible error is inconclusive.
- **Check the comparison.** Confirm the intended speed on the test screen, the same slot and module, ECC enabled, and a log covering the whole run. If a setting is pending, [check the BIOS queue](../bios-f09/README.md#check-the-active-settings). If POST fails, use the [recovery limits](../bios-f09/README.md#if-post-never-finishes) before attempting another change.
- **For a clean run**, complete the planned passes with zero data errors and no new ECC messages on screen or in the SEL. Recheck after the next normal boot. One clean pass on my B1 test was evidence for a workaround. It did not qualify the module for every workload.

## What changed

| Trial | What I observed |
| --- | --- |
| Kingston 32 GB at 2400 MT/s, earlier trial | ECC messages within 14 seconds with the data error count still at zero. |
| Samsung 16 GB at 2133 MT/s, earlier trial | No ECC message in a 22-second snapshot. I had changed both the module and speed. |
| SK hynix 32 GB at 2400 MT/s on Auto | ECC messages within 40 seconds. MemTest86 froze at 5 minutes 57 seconds. |
| Same SK hynix in B1 at 2133 MT/s | One complete pass with no data errors or ECC messages. No new ECC records in the SEL. The second pass was still running at my last check. |
| After moving the module to A1 and setting 1200 MHz (DDR4-2400 target) | Five new correctable records in seven seconds. The BMC still listed B1 at 2133 MT/s, so I couldn't verify the new speed from inventory. |
| Back at 1067 MHz | F09 confirmed the setting. The short check after boot showed no new ECC records. The completed pass above belongs to B1. |

## If errors return

- **The speed didn't change.** Compare pending and active BIOS values, then check the speed on the test screen. On one later attempt a Redfish request timed out even though the setting was queued. Read it back before retrying.
- **The log names an empty slot.** Mine named `DIMM_P0_A0` with only B1 populated. Check the physical slot and [compare the two inventory views](../hardware-monitoring/README.md#when-the-slot-looks-wrong) before replacing anything.
- **There are new ECC records.** Stop that run. Compare one variable at a time with a known-good compatible module or another supported slot. Restore your recorded values when abandoning a test. My original Auto setting had already produced errors. I would require a fresh test before trusting it with data.

### Isolate a module or slot

With power disconnected for each swap, label the modules privately. Hold the speed, ECC setting and test plan constant. Use only combinations listed for the board.

| Comparison | What to do with the result |
| --- | --- |
| Swap only the module in the same slot | If errors follow one module in repeated comparisons, set it aside and verify a compatible replacement in that slot. |
| Keep the known-good module and change only the supported slot | If the errors recur with different modules in the same physical position, check seating and the channel with the board supplier. Keep the suspect configuration out of service. |
| Errors return at the lower speed too | Stop using 2133 as a workaround. Retain the logs and investigate the platform and DIMM compatibility together. |

To undo this trial in Setup, restore the original values of both changed fields in the [settings table](#how-i-tested-2133-mts), check that ECC stays enabled, then save and verify the effective speed after POST. My starting values for both fields were `Auto`. If your starting values differ, restore yours. Restoring a failing setting is a diagnostic rollback only.

On Linux I also checked [EDAC](https://docs.kernel.org/admin-guide/RAS/main.html) after boot. Where the driver exposes these files, this reads the controller counters.

```sh
dir=/sys/devices/system/edac/mc
grep -H . "$dir"/mc*/ce_count "$dir"/mc*/ue_count
```

Mine read zero corrected and zero uncorrected after about 45 minutes at 2133 MT/s. That covers a separate Linux session. Missing files mean I have no EDAC reading. For more ways to isolate the fault, see [PassMark's troubleshooting guide](https://www.memtest86.com/troubleshooting.htm).

---

[← 03 · First boot and the BMC clock](../first-boot/README.md) · [Handbook](../../README.md) · [Next · 05 · Second NVMe, SlimSAS and PCIe →](../second-nvme/README.md)
