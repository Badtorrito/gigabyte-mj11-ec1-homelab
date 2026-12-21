[← Handbook](../../README.md) · [Find your symptom](../../README.md#find-your-symptom)

<a name="gigabyte-mj11-ec1-ot--getting-sys_fan1-rpm-and-fan-control-with-the-g431-mm0-ot-identity"></a>

# 02 · Fan monitoring and control

I could see the [rear Noctua](../building-the-nas/README.md#inside-the-case) spinning. IPMI said `No Reading` and Redfish returned `Absent`. On this board, a single underscore in the sensor name pointed me to a different piece of hardware.

**Tested 16 December 2026** · MJ11-EC1-OT · BIOS F09 · AMI MegaRAC 12.61.43 · AST2500

> [!WARNING]
> A wrong BMC map can affect CPU cooling. I tested one board at low load. Each map import restarted the management controller (BMC) and interrupted remote management. I had local access and could monitor the machine. I have no tested recovery procedure for an unreachable BMC. [Read the limits before making changes](#limits).

[Sensor checks](#how-i-identified-the-sensor) · [First test](#first-test) · [Paired map](#the-paired-map) · [Fan curves](#the-two-rules-i-kept) · [Results](#measured-response) · [Limits](#limits)

## 1. Identify the sensor

| Sensor | ID | Hardware on this board |
| --- | --- | --- |
| `SYS_FAN_1` | `0xA0` / 160 | Backplane controller |
| `SYS_FAN1` | `0xB9` / 185 | Onboard header, rear fan |

Only the first entry existed in my original sensor list. Changing the monitoring filter alone wouldn't have given me a reading.

**Choose the matching case after POST.** Run the [two read-only checks](#how-i-identified-the-sensor) below and keep the CPU fan reading as a reference. If the commands cannot reach the BMC, resolve local IPMI access first.

| What the sensor list shows | Next step |
| --- | --- |
| `SYS_FAN1` has a plausible RPM value | Leave the map alone. If the graph is empty, [fix the filter](#monitoring). |
| `SYS_FAN1` exists but has no RPM | [Check the fan and header](#when-the-sensor-exists-but-has-no-rpm) before touching the map. |
| Only the underscored names exist and the CPU sensor works | Compare your FRU, BMC version and [channel assignments](#channel-map) with mine. This was my starting point for the [paired map](#the-paired-map). |

### When the sensor exists but has no RPM

1. Check that the host is on and the fan is actually spinning. If cooling has failed, stop the workload and shut down safely. A blank reading cannot establish that the fan has stopped.
2. With the system shut down and all power disconnected, identify the board header by its printed label. Check the tach lead. For a comparison, connect a known-good compatible fan directly to the same header, leaving CPU cooling intact. Remove any splitter from that test.
3. After POST, compare the exact sensor in IPMI and Redfish. If direct connection restores RPM, reintroduce the original fan and intermediate cable separately. Keep the combination that gives stable readings without affecting CPU cooling.
4. If both fans spin but neither reports RPM, stop swapping parts. Record the header, sensor number and map version. My second entry, `SYS_FAN2` (186), stayed absent. I haven't verified control on that header.

## 2. What went wrong

Adding the tachometer inputs alone gave me a rear RPM reading and sent the CPU fan from 1050 to **3000 RPM** at idle. [I rolled back the first map](#first-test), then paired each new TACH input with a PWM output. I kept the original `G431-MM0-OT` product name and FRU data.

## 3. Verify the response

In the motherboard temperature trial, the rear fan settled at **750 RPM**, reached **1500 RPM** after a rule change and settled back at **750 RPM** when I restored `quiet35`.

![Three stages of one rear fan test. The quiet35 profile settled at 750 RPM, the temporary rule at 1500 RPM and the restored profile at 750 RPM.](fan-stages.png)

[View the chart](#measured-response) · [333 samples](measurements.csv) · [How to read the data](#reading-the-data)

---

**Test report** · This was an unofficial BMC configuration change. The XML below shows the differences I tested. It is not an installable image.

## How I identified the sensor

The board was an MJ11-EC1-OT with an EPYC Embedded 3151, a Noctua NF-A6x25 PWM on the CPU and a Noctua NF-A8 PWM at the rear. The [GIGABYTE G431-MM0 manual, p. 13](https://download.gigabyte.com/FileList/Manual/server_manual_e_G431-MM0_v1.0.pdf#page=13) lists one CPU and two system fan headers. The controller presented **three** system fan entries.

After POST I compared the FRU board and product fields, the IPMI sensor list and Redfish fan readings. These local Linux commands cover the IPMI part on a host with a working KCS interface. When sharing results, omit serial numbers and other identifying FRU fields.

```sh
ipmitool -I open fru print 0 | grep -E 'Board Product|Product Name'
ipmitool -I open sdr elist | grep -E 'CPU0_FAN|SYS_FAN|CPU0_TEMP|DIMMG0_TEMP|MB_TEMP'
```

| Observation | Before the change |
| --- | --- |
| FRU Board Product / Product Name | `MJ11-EC1-OT` / `G431-MM0-OT` |
| CPU0_FAN | 0xB8, 1050 RPM |
| SYS_FAN_1, SYS_FAN_2, SYS_FAN_3 | 0xA0–0xA2, no RPM in IPMI, absent in Redfish |
| 0xB9, 0xBA | Missing from the sensor records. Both returned IPMI completion code 0xCB when queried directly. |

A missing reading alone says nothing about the fan speed. The CPU sensor also gave me a reference for detecting side effects.

## Channel map

I compared the device maps in the 12.61.43 firmware. The G431 map directs the three underscored names to an ADT7462 on the backplane path. The MJ11 board map describes the two local system headers on AST2500 TACH2 and TACH3. In this firmware the MJ11-EC1-OT device map points to the MJ11-EC0-00 definition.

I started with the **G431 map** and kept its existing routes in their original order. TACH supplies a speed reading. PWM sets the drive request. An `ACCESS_PT` number identifies the BMC control point. The fan profile uses the fan sensor number in decimal.

| Fan name | Sensor hex / decimal | Input | Output | Control point | Change |
| --- | --- | --- | --- | --- | --- |
| SYS_FAN_1 | 0xA0 / 160 | ADT7462 FAN0 | ADT7462 PWM0 | 0x118 | Retained |
| SYS_FAN_2 | 0xA1 / 161 | ADT7462 FAN1 | ADT7462 PWM1 | 0x119 | Retained |
| SYS_FAN_3 | 0xA2 / 162 | ADT7462 FAN2 | ADT7462 PWM2 | 0x11A | Retained |
| CPU0_FAN | 0xB8 / 184 | AST TACH0 | AST PWM0 | 0x112 | Retained |
| SYS_FAN1 | 0xB9 / 185 | AST TACH2 | AST PWM2 | 0x114 | Added, rear fan measured |
| SYS_FAN2 | 0xBA / 186 | AST TACH3 | AST PWM3 | 0x115 | Added, no reading |

Copying point numbers directly from the other MJ11 map would have collided with existing G431 entries, including the CPU PWM point at 0x112. I used free IDs 0x114 and 0x115 following examples in four S252 maps in this firmware. These IDs are specific to this map.

## First test

I saved the BMC settings and fan profile before testing. The existing profile, which I called `cpu30i`, already had six rules. Its CPU rule started at 30% with points at 45 °C / 30%, 55 °C / 50% and 90 °C / 100%. The memory and drive backplane rules also targeted the CPU fan. I left all six rules in place during both map tests.

| Map and local SDR version | Fan inputs / PWM outputs | CPU fan | Rear fan | Observation |
| --- | --- | --- | --- | --- |
| Original · 1784052838 | 4 / 4 | 1050 RPM | No sensor | Reference |
| TACH only · 1784052839 | 6 / 4 | 3000 RPM | 2100 RPM | All 25 samples, CPU 27–31 °C |
| Original after rollback · 1784052838 | 4 / 4 | 1050–1200 RPM after settling | No sensor | All 44 original records restored |
| TACH and PWM · 1784052840 | 6 / 6 | 1200 RPM | 1050 RPM | All 41 samples, CPU 30–34 °C |

**The first attempt failed despite a valid rear RPM reading.** The CPU temperature stayed low and the saved profile matched in six checks. With the BMC still accessible I confirmed the test version and used *Clear external SKU*. After the BMC restarted I verified the original version, the 44 records, FRU, profile and actual fan speeds. This rollback was tested for the TACH-only version. I left the paired version in place.

### Undoing the TACH-only test

If CPU RPM jumps after a map import, check CPU, DIMM and board temperatures first. Never slow the fan to hide an alarm. If temperatures rise or cooling is uncertain, stop the workload and shut down safely.

1. With the BMC reachable, check the active SDR version and fan profile against the backup. My failed test had version `1784052839`, six inputs, four outputs and the original profile.
2. **Only for a confirmed, removable test overlay** with a known working underlying map, use *Clear external SKU* in the BMC's external SKU controls. This removes the external configuration and restarts the BMC. If the overlay predates your work or is needed by other hardware, leave it in place and get the correct recovery procedure first.
3. When management access returns, repeat the [sensor checks](#how-i-identified-the-sensor). Compare the original sensor list, profile, FRU and both temperatures and RPM at the same idle load. My CPU returned to 1050–1200 RPM and the extra fan records disappeared. That loss of the new reading was expected.
4. If the baseline doesn't return, stop. Don't clear the overlay again or import another package over an unknown state.

### Why adding an input may affect the CPU fan

My model of the controller groups the fan inputs and PWM outputs in their order of appearance, including configured backplane sensors with no current reading. The mapping logic appears to require a whole number of inputs per output. Six inputs and four outputs fail that check. In the model the target ID becomes zero, which does not represent a 0% duty request.

Of 234 readable AST2500 maps examined in this firmware, 233 had both groups populated. All 233 had a whole-number ratio. This supports the explanation. The tests did not establish the exact fallback action inside the BMC or measure an electrical PWM waveform.

## The paired map

For clarity, these are the **added elements only**. I placed the TACH entries after the existing TACH0 block and the PWM entries after the existing PWM0 block. The root model stayed `G431-MM0-OT`. I changed the local SDR version from 1784052838 to 1784052840. The intervening number belonged to the failed test. These are local version choices.

```xml
<TACH chnl="2">
    <SENSOR name="SYS_FAN1" no="0xb9" scan="ON,2" sdr="OB_FAN" />
</TACH>
<TACH chnl="3">
    <SENSOR name="SYS_FAN2" no="0xba" scan="ON,2" sdr="OB_FAN" />
</TACH>
```

```xml
<PWM chnl="2">
    <ACCESS_PT no="0x114" sdr="PWM" />
</PWM>
<PWM chnl="3">
    <ACCESS_PT no="0x115" sdr="PWM" />
</PWM>
```

The BMC web interface accepted a local external map package containing only `model_patch/G431-MM0-OT.xml` as its payload. The XML fragments above cannot be imported on their own. I left `SKU.xml`, the FRU data, BIOS and firmware versions alone. I handled fan profiles separately. The host kept running while the BMC restarted.

### Applying and checking a paired map

I would take this route only if the onboard records are missing and I can restore a known working map. The original controller configuration and my fan profile were separate backups. An export of the settings alone did not give me a recovery image.

1. Record the working SDR version, FRU names, CPU and rear RPM, temperatures and active rules. Confirm that local access will remain available when the management session drops. If you have only remote access, stop here.
2. Match the exact board, product, firmware and original map. Compare the candidate with the [six routes](#channel-map). Reject any package that changes the existing routes, reuses a control point or adds TACH without its matching PWM output.
3. I used the BMC's external map import with one verified `.zi_` package and waited for the BMC to restart. Keep the existing fan profile. If the import response is lost, check the active SDR version before doing anything else. Never submit the package twice because of a timeout. If you cannot verify the package or your controller has no matching import, ask the board supplier for a compatible map. The XML excerpts are insufficient to construct a verified package.
4. After the controller returns, check the SDR version, local IPMI, Redfish and fan behaviour at idle. I monitored both fans for ten minutes and checked for new cooling alarms in the [event log](../hardware-monitoring/README.md#read-the-log). A new rear reading counts only if CPU cooling remains normal. If it changes unexpectedly, use the [rollback checks](#undoing-the-tach-only-test) before trying a profile.

I checked the same 44 records plus the new 0xB9 and 0xBA entries, for 46 in all. I cross-checked the readings with local IPMI and Redfish. The CPU fan increased from 1050 to 1200 RPM, about 14%. At this point I had verified the tachometer and observed the CPU fan at idle. I still needed evidence that a rule targeting 185 could control the rear fan.

## Temperature rules

I ran two separate trials. The first ended with a profile that had no rule for the rear fan. The second ended with a profile that explicitly controlled it. That difference matters when comparing the final speeds.

### When the rear fan stays fast

1. Check which profile is **active** and which rules target the rear sensor. Save a copy before editing. A profile that omits 185 gave me no way to request the previous rear speed.
2. If an earlier profile already controlled that fan safely, select it and read it back. Otherwise, on my verified paired map I copied the working CPU profile, kept all six existing rules, added [two slope rules](#the-two-rules-i-kept) for 185 and selected the new copy. The percentages below are specific to my fans and low-load test.
3. Compare CPU, DIMM and board temperatures and both speeds over several polling intervals at similar load. On my build the first sample after switching profiles could still show the old speed. Check both curves. A warm board can still request high RPM with a cool CPU.
4. If the rear fan stays high after the temperatures settle, compare each rule's input and target with the saved profile. If either fan stalls or cooling changes unexpectedly, restore the last verified profile if safe, verify both fans, and shut down if cooling is uncertain. Don't lower a minimum to chase my RPM values.

### CPU rule trial

I copied the existing profile and added one test rule for fan **185**. The input was CPU0_TEMP (1), with a 35% initial request and points at 30 °C / 35%, 33 °C / 65% and 60 °C / 100%. I chose low temperature points to see a change during light activity.

- The baseline gave 1050 RPM in all 25 samples.
- During the 50-sample test the rear fan ranged from 750 to 1500 RPM. Local IPMI confirmed both extremes. The CPU fan stayed between 1050 and 1200 RPM.
- After I switched back to the original profile, the rear fan stayed at 1500 RPM for all 25 samples. Seven further checks after deleting the temporary profile gave the same result. The restored profile had no rule for 185.

**Check actual RPM after restoring a profile.** The saved configuration matched the original. The rear speed did not return to 1050 RPM during that observation period.

### The two rules I kept

In a profile I named `quiet35` I kept the original six rules and added two slope rules, both targeting only 185. Both started at 35% with hysteresis set to 0. The percentages below are requested values.

| Point | CPU0_TEMP (1) | MB_TEMP (8) |
| --- | --- | --- |
| 1 | 40 °C / 35% | 35 °C / 35% |
| 2 | 45 °C / 40% | 40 °C / 50% |
| 3 | 55 °C / 55% | 45 °C / 65% |
| 4 | 65 °C / 75% | 50 °C / 80% |
| 5 | 75 °C / 100% | 55 °C / 100% |

### Motherboard rule trial

To isolate the motherboard rule I changed only its points in a temporary copy. At a constant board temperature of 32 °C the copy requested 70%, while the CPU rule still requested 35% at 31 °C. The temporary board curve was 25/35, 30/70, 40/70, 50/80 and 55/100 (°C/%).

| Phase | Rear RPM | CPU fan RPM |
| --- | --- | --- |
| First activation of quiet35 | First sample 1500, then 9 × 750 | 1050–1200 |
| Temporary board rule, approximately one minute | First sample 750, then 10 × 1500 | 1050–1200 |
| Back on quiet35, 601 seconds | 121 × 750 | 121 × 1200 |

The response is consistent with the higher request taking precedence in this case. During the final run the CPU measured 31–38 °C, the DIMM 30–33 °C and the board 32–33 °C. Six local IPMI checks agreed with Redfish. I removed the temporary profile.

### Measured response

![Rear fan readings change from 750 to 1500 RPM and back to 750 when only the motherboard rule is changed. The CPU fan stays between 1050 and 1200 RPM.](fan-response.svg)

*The chart shows a short window of the board test. Each point is a reading. The last 121 rear fan samples over 601 seconds were all 750 RPM.*

[Read the data](#reading-the-data) · [View all 333 samples](measurements.csv)

## Monitoring

1. Compare the live IPMI sensor name and number with the fan in Redfish. If neither has a fresh value, [check the sensor first](#1-identify-the-sensor).
2. In the monitoring item, inspect the source value before filtering. My old filter selected `SYS_FAN_1` (160). I saved that configuration and selected the numeric ID **185** for the measured `SYS_FAN1`. Match the field and data type your collector actually returns. Don't rename the graph and leave the old filter in place.
3. Wait for fresh samples. Compare their timestamps and RPM with the BMC. I got three consecutive readings of 1050 RPM. If the item updates but the graph stays blank, check the series binding and time range. If the source updates but the item does not, test its filter against a fresh response and restore the old filter if you selected the wrong channel.
4. Keep missing readings distinct from zero. Check the missing-data alarm separately. A working graph alone doesn't prove that a notification will arrive.

## Limits

- Of the two added system fan entries, only **SYS_FAN1** produced a measured response. SYS_FAN2 was present in the records and reported absent. I cannot confirm control of a second fan.
- These tests cover low temperatures. I did not validate sustained full load, cold-start reliability, a stalled fan, a firmware update or physical recovery after loss of BMC access.
- The minimum setting depends on the fan and case. I measured RPM, with no electrical duty or acoustic measurements. The curves are examples from this build.

## Reading the data

[measurements.csv](measurements.csv) contains 333 Redfish samples. Elapsed time restarts in each series and preserves the recorded gaps. The two map tests use second-resolution timestamps. The profile trials use millisecond timestamps. The CSV omits restarts, setup checks and separate IPMI cross-checks. The chart shows a short window of the board trial.

| Series | Rows | Meaning |
| --- | ---: | --- |
| tach_only | 25 | Stable window after the first import |
| paired | 41 | Second import with the old profile |
| cpu | 100 | 25 baseline, 25 idle and 25 cooling with the test rule, 25 after returning to the earlier profile |
| board | 167 | 25 baseline, 10 initial, 11 temporary board rule, 121 final |

## Thanks and follow-up

Thank you to [Gizmo_Ger on Hardwareluxx, post #1827](https://www.hardwareluxx.de/community/threads/gigabyte-mj11-ec1-nas-server.1345281/page-61#post-31229844) for the pointer and the [detailed work on 12.61.39](https://github.com/Gizmo-Ger/sys-fan-mj11-g431mm0/blob/main/SYS_FAN_HOWTO.md). That led me to compare the two hardware maps. Gizmo_Ger's notes also credit [PeterF on ServeTheHome](https://forums.servethehome.com/index.php?threads/gigabyte-mj11-ec1-epyc-3151-mystery.41395/post-407547) and [Oliver Obenland](https://oliver.obenland.it/gigabyte-mj11-ec1-alle-luefter-per-pwm-steuern/) for earlier work on product identity and fan behaviour.

If you have measured **SYS_FAN2 (0xBA)** on this board, I would be interested in the BMC version, product name and RPM response. Please leave out serial numbers, IP addresses and FRU dumps.

I used AI assistance to compare the maps, analyse sensor readings, illustrate the three stages and write this report. The [chart](#measured-response) and [CSV](measurements.csv) use readings from my hardware.

---

[← 01 · Building the NAS](../building-the-nas/README.md) · [Handbook](../../README.md) · [Next · 03 · First boot and the BMC clock →](../first-boot/README.md)
