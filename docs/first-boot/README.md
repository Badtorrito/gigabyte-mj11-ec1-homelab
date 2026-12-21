[← Handbook](../../README.md) · [Find your symptom](../../README.md#find-your-symptom)

# 03 · First boot and the BMC clock

**Moving one jumper got me into BIOS Setup. The BMC clock still jumped back to 2021.** I could finally watch a complete boot and see exactly when the date changed. The firmware update came later.

**Tested 12–13 December 2026** · MJ11-EC1-OT · BIOS F09 · MegaRAC 12.49.06 → 12.61.43

[POST loop](#the-post-loop) · [Clock jumps](#the-clock-jump) · [Session expired](#what-changed-after-i-set-the-clock) · [BMC update](#the-extra-confirmation)

## The POST loop

The remote console showed `Reading BMC FRU…`, then POST code `62`, then `No Signal`. The dashboard still said **Host Online**. The host had power, but I never saw it complete its power-on self-test (POST) during that loop.

> [!WARNING]
> Shut down and disconnect all power feeds before touching the board. Check the pin numbers and jumper diagram for your exact board revision. Clearing CMOS can reset your settings.

On my board, I put **`CLR_CMOS` back on pins 1–2**, the normal position. On the next start I could enter Setup, and subsequent starts reached it consistently. I did this while the BMC was still on 12.49.06. I left the board's identification data (FRU) alone. The message on screen was the last thing I could see before the video dropped.

I used the [GIGABYTE G431-MM0 manual, page 34](https://download.gigabyte.com/FileList/Manual/server_manual_e_G431-MM0_v1.0.pdf?v=ddad7dd839c15d10e97a45a994b654e0#page=34) for the jumper and [pages 38–39](https://download.gigabyte.com/FileList/Manual/server_manual_e_G431-MM0_v1.0.pdf?v=ddad7dd839c15d10e97a45a994b654e0#page=38) for the Main screen. My board and product names differ, as described in [Chapter 02](../fan-control/README.md#channel-map).

### If the loop continues

1. Before touching the jumper, check whether the host actually starts. If the OS becomes reachable while KVM loses video, investigate the console separately. `Host Online` by itself only told me power was on.
2. Save the last POST code and [recent SEL records](../hardware-monitoring/README.md#read-the-log). With power removed, compare the jumper with the diagram. If it is already in its normal position, leave it there. Code `62` alone doesn't identify the fault.
3. After correcting a misplaced jumper, check that you can enter Setup, read the installed memory and complete a later boot. [Recheck the settings](../bios-f09/README.md#what-i-would-check-after-post) before returning the machine to service.
4. If the loop persists, remove power again and check one known-good compatible DIMM in a [documented first slot](../memory-ecc/README.md#how-i-tested-2133-mts). Record what changed. If the same loop persists, send the board revision, POST sequence and sanitised log to support. I wouldn't rewrite the FRU or flash the controller on the strength of the last KVM message.

## The clock jump

I initially had two dates from 2021. Only one of them was the clock I could set.

| BIOS Main field | What I saw | How I used it |
| --- | --- | --- |
| Build Date and Time | 14 September 2021 | Identified the BIOS build |
| System Date and System Time | 1 January 2021, 09:14:18 | Checked the host's real-time clock (RTC) |

Automatic time synchronisation was enabled on the management controller (BMC). I could see a current date there before the host started. To find out **when** that changed, I exported the System Event Log (SEL) before clearing anything.

### Correct the clock that jumps

1. Before a planned boot, record a trusted UTC reference and the BMC time with its time zone. Save the SEL privately. Put guests and services that depend on accurate time into maintenance before correcting a large error.
2. Enter **BIOS Setup → Main**. If the editable date or time is wrong, correct **System Date** and **System Time** using the RTC convention already used by the OS. Leave the build date alone. Save and restart.
3. Re-enter Setup and compare the clock with the reference. Check the BMC through the same POST and look for a [new clock change](#read-the-records-in-sequence). Success means the host retained the time and the controller didn't jump back to 2021.
4. If the RTC loses time again, record whether it happened on a warm reboot or only after power was removed. Have the RTC supply and battery checked against the board manual before replacing parts. If only the BMC differs, [check NTP and the time zone](#one-hour-offset-or-session-expired).

### Read the records in sequence

Sorting by timestamp would have put the end of this boot years before its beginning. I used the record IDs within this export. Here is one boot with the unrelated entries left out.

| SEL record | Displayed date and time | Event |
| --- | --- | --- |
| `05B9` | 12 Dec 2026 · 14:53:12 | OEM System Boot Event |
| `05BB` | 12 Dec 2026 · 14:53:27 | BMC Timestamp Clock Synch, before |
| `05BC` | 1 Jan 2021 · 01:27:46 | BMC Timestamp Clock Synch, after |

The useful interval is the **15 seconds from the first row to the second**. The next row shows the clock change itself.

Across 1,022 records I counted **106 matching pairs** that went from 12 December 2026 to 1 January 2021. I matched consecutive BMC records with generator ID low byte `20h` and Event Data 2 values `00h` then `80h`. I measured from the preceding boot record to the first record of each pair. The export also contained BIOS clock events, which I excluded from this count.

| Delay after boot event | 13 s | 14 s | 15 s |
| --- | ---: | ---: | ---: |
| Matching pairs | 30 | 74 | 2 |

## What changed after I set the clock

1. **Host RTC.** I corrected System Date and System Time, saved, restarted and went back into Setup to check that the values had stuck. I saw no jump to 2021 on that boot. My MegaRAC session stayed open through POST.
2. **One-hour offset.** I still saw a separate 3,600-second step in the BMC's HTTP `Date` header. It was visible outside the dashboard too. I kept this observation separate from the jump to 2021.
3. **Later check.** After the BMC update I saved the local time zone with NTP enabled. Across 352 HTTP responses the controller's clock stayed within two seconds of the reference computer's UTC clock. I saw no one-hour step during that short check.

I had seen intermittent `Session Expired` messages earlier. They stopped during my follow-up tests, starting **before** the firmware update. I couldn't establish what caused the logouts or whether the RTC battery was healthy. I didn't repeat the RTC retention test with all power removed after the correction.

### One-hour offset or Session Expired

- **Compare like with like.** Compare the controller's HTTP `Date` header with UTC and the dashboard with local time. If UTC agrees, check the selected time zone and daylight saving rules before touching the RTC. Changing the host by an hour to match a display can create another error.
- **Check the BMC clock settings.** My zone was unset. In **MegaRAC → Settings → Date & Time**, I kept **Automatic NTP Date & Time** enabled, checked the primary server, chose my local zone in **Select Time Zone** and saved. Use a time source reachable from the management network. A save can end the current session. Sign in again and check that the zone and source were retained.
- **Verify through POST.** Compare several samples before and after the next planned boot. If UTC still drifts, check NTP reachability and synchronisation status. If the clock stays correct but the session expires again, compare the elapsed time with the configured session timeout and inspect the BMC audit log. Record whether a new session behaves the same way. I haven't isolated a logout cause.

## The extra confirmation

I saw **Processing** after choosing **Proceed to Flash** and left the wizard overnight. In the morning I found it waiting for another confirmation. The write only started once I confirmed it.

> [!WARNING]
> A firmware write can leave the management controller inaccessible. Check the supported update path and recovery options for your hardware first. Keep power stable and avoid interrupting an update or starting a second one while its state is unclear.

**Before taking another action, identify the stage.**

1. Keep the existing wizard open. Look for a confirmation dialog in that window. If you have an explicit prompt, recheck the device, target, image, preservation choices and update window before confirming once. Cancel only at a clearly identified pre-write stage if they don't match.
2. If a write is underway or its state is unclear, leave power and the session alone. Don't refresh, resubmit, reset the BMC or start another update. If the vendor's expected window passes without a clear result, record the last screen and ask the supplier how to establish the state.
3. Once the documented update and restart have completed, sign in again and open **Maintenance → Firmware Information**. Check the BMC version, management access, sensors, clock and KVM. If the old version remains or access doesn't return, preserve the evidence and stop before another attempt.

| Check | What I verified on this board |
| --- | --- |
| Before the update | I backed up the configuration and checked the package's `projects.txt` for both `G431-MM0-OT` and `MJ11-EC1-OT`. A configuration export alone cannot recover a failed flash. |
| In MegaRAC | The host was off. Under **Maintenance → Firmware Update** I selected the **BMC** target and `rom.ima_enc` with **Preserve all Configuration** selected. The archive also contained `126143.bin` for a different update method. |
| After the confirmation | The controller briefly stopped responding. Once it returned, I signed in again and read **12.61.43** under BMC Firmware Information. BIOS remained **F09**. |
| Next host start | POST completed and the remote console worked. I checked the clock again separately. |

GIGABYTE's [illustrated MegaRAC update sequence, steps 5–11](https://www.gigabyte.com/ca-fr/security/security-advisory/1766) shows the separate verification and flash screens for an earlier release. My results cover the versions above. I did not verify recovery from a failed update or compare every preserved setting.

I now check three things separately after a change. Can I reach Setup? Does the date survive POST? Which firmware version does the controller report after I sign back in?

---

[← 02 · Fan monitoring and control](../fan-control/README.md) · [Handbook](../../README.md) · [Next · 04 · Memory compatibility and ECC errors →](../memory-ecc/README.md)
