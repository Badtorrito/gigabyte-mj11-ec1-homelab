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

## The clock jump

I initially had two dates from 2021. Only one of them was the clock I could set.

| BIOS Main field | What I saw | How I used it |
| --- | --- | --- |
| Build Date and Time | 14 September 2021 | Identified the BIOS build |
| System Date and System Time | 1 January 2021, 09:14:18 | Checked the host's real-time clock (RTC) |

Automatic time synchronisation was enabled on the management controller (BMC). I could see a current date there before the host started. To find out **when** that changed, I exported the System Event Log (SEL) before clearing anything.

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

## The extra confirmation

I saw **Processing** after choosing **Proceed to Flash** and left the wizard overnight. In the morning I found it waiting for another confirmation. The write only started once I confirmed it.

> [!WARNING]
> A firmware write can leave the management controller inaccessible. Check the supported update path and recovery options for your hardware first. Keep power stable and avoid interrupting an update or starting a second one while its state is unclear.

| Check | What I verified on this board |
| --- | --- |
| Before the update | I backed up the configuration and checked the package's `projects.txt` for both `G431-MM0-OT` and `MJ11-EC1-OT`. A configuration export alone cannot recover a failed flash. |
| In MegaRAC | The host was off. I selected the **BMC** target and `rom.ima_enc` with **Preserve all Configuration** selected. The archive also contained `126143.bin` for a different update method. |
| After the confirmation | The controller briefly stopped responding. Once it returned, I signed in again and read **12.61.43** under BMC Firmware Information. BIOS remained **F09**. |
| Next host start | POST completed and the remote console worked. I checked the clock again separately. |

GIGABYTE's [illustrated MegaRAC update sequence, steps 5–11](https://www.gigabyte.com/ca-fr/security/security-advisory/1766) shows the separate verification and flash screens for an earlier release. My results cover the versions above. I did not verify recovery from a failed update or compare every preserved setting.

I now check three things separately after a change. Can I reach Setup? Does the date survive POST? Which firmware version does the controller report after I sign back in?

---

[← 02 · Fan monitoring and control](../fan-control/README.md) · [Handbook](../../README.md) · [Next · 04 · Memory compatibility and ECC errors →](../memory-ecc/README.md)
