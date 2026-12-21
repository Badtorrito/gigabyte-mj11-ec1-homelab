[← Handbook](../../README.md) · [Find your symptom](../../README.md#find-your-symptom)

# 06 · BIOS F09 and firmware limits

**If the board hangs during PCIe setup, how can I get my settings back?** I wanted to answer that before trying to split the eight lanes on `U2_2`. When I compared the factory defaults with my last saved `Setup` record, **32 bytes differed**. Getting the board to start again and getting my exact settings back became two separate questions.

**Checked 15–21 December 2026** · MJ11-EC1-OT · AMD EPYC Embedded 3151 · BIOS F09 · MegaRAC 12.61.43

[Settings](#check-the-active-settings) · [Power On](#will-the-board-start-after-a-power-cut) · [Bifurcation](#can-u2_2-run-as-two-x4-ports) · [Verify](#what-verify-returned) · [UEFI shell](#can-the-uefi-shell-change-setup) · [Rollback test](#what-i-could-restore-in-memory) · [Recovery](#if-post-never-finishes)

![Two separate tests. For settings I checked the pending value, restarted, read it back and restored the original. For the BIOS image I stopped after Verify and never wrote or booted it.](firmware-checks.svg)

## Check the active settings

My BMC reports two names. The board is `MJ11-EC1-OT` and the product is `G431-MM0-OT`. I checked the actual BIOS version and the options exposed on this board before using the [GIGABYTE Redfish reference](https://download.gigabyte.com/FileList/Manual/server_manual_redfish_v1.8.0.pdf?v=9e9a4b10b306d00d59b54b335a0e3678#page=66).

These are the **read-only** requests I used with an authenticated Redfish client over verified HTTPS. The paths belong to my controller. Follow the links in your own system resource if its instance name differs.

| Request | What to look for |
| --- | --- |
| `GET /redfish/v1/Systems/Self` | BIOS version and power restore policy |
| `GET /redfish/v1/Systems/Self/Bios` | The active `Attributes` and the name of the attribute registry |
| `GET /redfish/v1/Systems/Self/Bios/SD` | Settings waiting to be applied on this BMC |

When my queue was empty, the last path returned `404 ResourceMissingAtURI`. I had already seen the same path return the queued fields. A 404 on an unfamiliar system could also mean the path is wrong.

**My check for a single change**

1. Save a private copy of the active attributes and check the queue. If there are unrelated pending changes, resolve those first.
2. Check the registry for the field name and allowed values. Record the original value and plan how to get back into Setup before changing it.
3. After staging a change, read the queue again. During my [memory tests](../memory-ecc/README.md#if-errors-return) a request timed out, but the new value was already there.
4. After a planned restart, compare active settings with the baseline. Check the hardware separately. When reverting, repeat both checks.

### After a timeout or a pending change

Read the active attributes and the pending resource again before sending another request. I use the following decision table for a single intended change.

| What I read back | Next action |
| --- | --- |
| The target is active and nothing related is pending | Check the device or policy itself. A matching BIOS value alone cannot prove the hardware changed. |
| The old value is active and only the intended change is queued | Don't submit it again. At the planned restart let POST finish, read both resources again and check the hardware. |
| Neither view contains the change | Confirm the resource path, firmware version, field name, allowed values and any error response. If necessary use the documented Setup menu in a maintenance window. |
| Other changes are pending or the queue is unreadable | Stop before restarting. Identify who staged them and what they would apply. A timeout alone gives no basis for clearing the queue. |

If a value reverts after POST, save the exact error and compare the registry and prerequisites with your firmware. If the setting was only a trial, restore the recorded value through Setup, save, then verify both views after a normal boot. If POST stops, [check which recovery options can still run](#if-post-never-finishes).

Here is what I saw in the [second NVMe tests](../second-nvme/README.md#what-i-tried-on-f09). I tested each change separately.

| F09 field | Original | Trial | Final |
| --- | --- | --- | --- |
| `Rome0028` · PCIe Link Training Type | 1 Step | 2 Step | 1 Step |
| `GBT0149` · Target Link Speed | Auto | Force to 5.0 GT/s | Auto |

After each rollback I compared **all 331 active attributes** with my original snapshot. They matched. The training change affected the reported capabilities of three other ports. I couldn't confirm the scope of the speed limit. I wouldn't recommend either setting as a fix.

## Will the board start after a power cut?

I had recorded `Power On` before a memory test. After POST I found `Power Off`, even though the pending changes had contained only the two memory fields. I couldn't explain the difference. Since then I check this setting after unrelated BIOS work too.

For automatic startup after AC returns, I selected **Ac Loss Control → Power On** in F09, saved and checked the active value after POST. **The BMC still said always-off.** Even with no pending BIOS change, the two settings disagreed. These were the final values after I corrected the controller policy separately.

| Interface | Value I saw |
| --- | --- |
| F09 · `Rome0212` | `Power On` |
| Redfish system · `PowerRestorePolicy` | `AlwaysOn` |
| IPMI chassis power restore policy | `always-on` |

### BIOS says Power On but the BMC says always-off

1. Decide whether unattended startup is appropriate. Record the original BIOS and BMC values separately. On the local Linux host with IPMI access, run these checks and compare the result with `PowerRestorePolicy` in the [system resource](#check-the-active-settings).

```sh
ipmitool -I open chassis status
ipmitool -I open chassis policy list
```

2. Check **Power Restore Policy** in the status output. The list shows supported choices. If all three views already agree, stop. I saw `always-off` in status, `AlwaysOff` in Redfish and `Power On` in the active BIOS. My controller listed `always-on` as supported.

> [!WARNING]
> The next command **changes the persistent BMC policy**. The machine may power up when AC returns, including after service work. Use it only if this is the intended policy, the host and controller are identified and the option is supported. I made no change to the UPS.

3. On that specific mismatch I used one local [IPMI policy change](https://manpages.debian.org/bookworm/ipmitool/ipmitool.1.en.html) with administrative privileges.

```sh
ipmitool -I open chassis policy always-on
```

4. Read `chassis status`, Redfish and the active BIOS again. I checked twice about a minute apart and again after a later boot. All three matched the table. If views still disagree, retain the readbacks and stop repeating writes. To undo **my** BMC change, the previous choice was `ipmitool -I open chassis policy always-off`. Use the original value for your system and verify it again. Restore the BIOS separately if you changed it.

**The policy persisted.** The earlier start was manual. I haven't demonstrated an unattended start after a controlled AC outage. Don't interrupt a live NAS to check this.

## Can U2_2 run as two x4 ports?

I wanted to know whether the eight lanes could be split so that two devices on a passive adapter could each get four lanes. This is called **PCIe bifurcation**. With my [single-drive AXAGON](../second-nvme/README.md#which-connector), I was still trying to get one device to appear. The missing controller alone doesn't establish a need for bifurcation.

| Evidence | What it showed on my board |
| --- | --- |
| Setup and the Redfish registry | `U2_2` (`GBT0066`) offered `Disabled` and `Enabled`. The separate I/O ROM field (`GBT0005`) offered no lane split. |
| Offline analysis of two matching F09 reads | The normal enabled path described one x8 port, lanes 23 through 16. Another branch described two x4 groups, 23 through 20 and 19 through 16. |
| Saved settings and live readback | All 27 stored Setup records I examined used the normal enabled value for this field. The live setting also read `Enabled`. |

**I found no supported x4+x4 selector in F09.** The lane numbers describe the firmware's view of the port. I haven't traced the physical wiring through to the AXAGON. I have never booted this board with `U2_2` split into two x4 ports.

**If you need two drives**, check the adapter specification before changing the board. A passive card that requires two x4 links needs a supported split for that exact port. Ask the supplier to confirm support on your board revision. If none is documented, use a supported storage connection or a compatible card with its own PCIe switch, subject to power, space and boot support. I haven't tested a switch card here. For one missing SSD, [isolate the single path first](../second-nvme/README.md#when-the-controller-is-missing).

## What Verify returned

I wanted to distinguish a general speed setting from a limit intended specifically for `U2_2` during early link training. I compared two BIOS images at the BMC's **Verify** stage on 21 December. The Gen2 experiment below concerned speed only. Neither image tested a lane split.

| Image presented to the BMC | HTTP status | Response body |
| --- | --- | --- |
| Reference image from my board | 200 | `[]` |
| Test copy with a Gen2 limit intended for U2_2 | 200 | `[]` |

At first I marked the result inconclusive. The empty array contained no explicit verdict. After reviewing the controller software offline, I interpreted both replies as a pass at the Verify stage. Whether the board would boot and detect the Samsung remained open.

**I stopped at Verify.** I didn't program either BIOS image or restart the host for these checks. The running BIOS stayed on F09. The [MegaRAC update in chapter 03](../first-boot/README.md#the-extra-confirmation) was a separate operation that actually changed the BMC firmware.

**If your own Verify screen shows an empty response**, first establish the target and current stage. Save the package identity and status privately. If the wizard is clearly awaiting approval and you only intended verification, leave the update uncommitted using its documented exit. Check the running version and controller health afterwards. If a write might already be underway, [follow the update precautions](../first-boot/README.md#the-extra-confirmation). An HTTP success code alone is no reason to flash, retry or restart.

## Can the UEFI shell change Setup?

Linux couldn't see `Setup` through its standard UEFI interface. I found support for UEFI variables in the built-in shell, which left me with three questions.

- **Will the shell start?** The BMC offered `UefiShell` as a boot target. Linux and Redfish both showed Secure Boot enabled. In the F09 startup paths I reviewed, the firmware skipped the built-in shell with Secure Boot on. I didn't try to launch it on this board.
- **Could the shell write `Setup`?** I examined 364 executable components inside F09 and traced 19 references to the UEFI `VariableLock` protocol in nine modules. I found no explicit request to lock `Setup` in those paths. I couldn't confirm write access or whether an unsupported value would survive the next boot.
- **Would my own EFI application run?** Redfish reported `DeployedMode`. I couldn't establish that the board would trust an application of my own. I left Secure Boot and its trust settings unchanged.

I didn't build or run an EFI executable. I could still test whether my restore logic would catch an outdated copy of my settings.

**If the boot target does nothing**, check whether normal Setup still opens. If so, use the supported menu to restore the individual setting you recorded. If the shell was only a proposed recovery tool, leave Secure Boot and its trust database alone. I would ask the vendor for a supported recovery method before depending on an EFI program I haven't seen boot.

## What I could restore in memory

I used a Python model on copies of **27 saved records** from one board. They contained **15 distinct versions** of the same 513-byte `Setup` block. The two matching firmware reads gave me the same history, so I counted it once. These raw bytes are a different view of the configuration from the 331 attributes I compared through Redfish.

| Test on a copy in memory | Result |
| --- | --- |
| Change only the byte for `U2_2`, then restore the original record | All 27 records matched the original byte for byte |
| Simulate a bad readback at each position, one byte at a time | All 13,851 cases detected (27 × 513) |
| Try a restore against a different version of the configuration | All 210 mismatched pairs rejected (15 × 14) |

The last test mattered most to me. If I changed a memory setting after saving my copy, restoring the entire old block could undo that change too. The model stopped when the rest of the record differed.

**These tests ran entirely in memory.** They exercised my comparison logic. I never called the board's UEFI services, wrote `Setup` or tested whether a change would survive POST.

## If POST never finishes

> [!WARNING]
> I haven't demonstrated recovery from a failed BIOS write on this board. A responsive BMC and a saved image would still leave me without a proven recovery procedure.

If the board stops while setting up PCIe, which recovery options can it still reach? I traced the startup sequence in both copies of F09.

| Recovery option | When it could help | Limit on this board |
| --- | --- | --- |
| Physical `CLR_CMOS` jumper | F09 can make factory defaults available before it chooses the PCIe layout for `U2_2` | This depends on working firmware recognising the clear. I didn't measure the jumper's effect on that decision. |
| Redfish `Bios.ResetBios` | The BMC advertises a request to restore defaults | The F09 code I found handles it after early PCIe setup. POST could stop before then. |
| UEFI shell or a recovery application | Once the board can start the shell or application | Early POST failures can prevent either from running. |

**If POST has stopped**, first rule out an active firmware write. If one is possible, don't interrupt power. Otherwise save the POST code and SEL, identify the last change and check [the jumper and minimum memory configuration](../first-boot/README.md#if-the-loop-continues). If Setup still opens, undo only that change there. If it never opens, use the board revision's documented recovery instructions with local access. A jumper cannot substitute for a verified firmware recovery procedure. If the board remains stuck, stop and give the supplier the board revision, last working settings and POST sequence.

### What clearing CMOS could restore

In the early startup code, `NvramPei` can supply `Setup` from the factory defaults (`StdDefaults`) when it recognises a CMOS clear. This happens before F09 chooses the lane layout. The factory setting for `U2_2` is **Enabled, one x8 port**. This makes the jumper a plausible way back from a bad setting on an otherwise working F09 installation.

[Putting the jumper back in its normal position](../first-boot/README.md#the-post-loop) got my original system through POST. Both firmware reads already showed the normal x8 setting in the saved record as well as in the defaults. I didn't record which copy the board used on that boot. I haven't demonstrated a return from x4+x4 to x8.

[GIGABYTE documents the jumper on pages 34–35](https://download.gigabyte.com/FileList/Manual/server_manual_e_G431-MM0_v1.0.pdf?v=ddad7dd839c15d10e97a45a994b654e0#page=34). Check the exact board revision and disconnect all power before touching it.

### What I would check after POST

The **32 differing bytes** don't tell me how many menu options changed. With a private copy of the original settings in hand, I would make three checks after a successful boot.

1. [Compare the active values and the queue](#check-the-active-settings) with the saved baseline.
2. Recheck [Power On](#will-the-board-start-after-a-power-cut) and the [memory settings](../memory-ecc/README.md#if-errors-return). I had already seen the power policy change after a memory test.
3. [Check the PCI device list](../second-nvme/README.md#check-for-the-controller-first) to see what the hardware actually detected.

If a value differs, restore only known settings needed for this machine through the supported menus, one group at a time. Verify boot order and disk identity before starting the storage workload. Stop if expected devices are missing. Don't write an old 513-byte record over the current configuration.

The BMC showed one BIOS update target and no bank selector. I couldn't confirm a fallback bank. I left the test image unflashed. My [next proposed comparison](../second-nvme/README.md#what-would-narrow-it-down) changes a card and leaves F09 alone.

---

[← 05 · Second NVMe, SlimSAS and PCIe](../second-nvme/README.md) · [Handbook](../../README.md) · [Next · 07 · Hardware monitoring, IPMI and Redfish →](../hardware-monitoring/README.md)
