[← Handbook](../../README.md) · [Find your symptom](../../README.md#find-your-symptom)

# 07 · Hardware monitoring, IPMI and Redfish

**My MJ11 showed 10 events in Redfish and 13 in MegaRAC.** Redfish also advertised a maximum of 150. When I asked the controller how it allocated space for the System Event Log (SEL), I found room for **1,022 records**. That changed how I monitored memory errors.

**Tested 13–15 December 2026** · MJ11-EC1-OT · MegaRAC 12.61.43 · BIOS F09

[Read the log](#read-the-log) · [Fix the percentage](#calculate-sel-usage) · [Check event time](#is-this-a-new-error) · [Missing readings](#when-a-reading-disappears)

## Read the log

From a separate computer I can check the BMC even while the host is running MemTest86. These [ipmitool commands](https://manpages.debian.org/bookworm/ipmitool/ipmitool.1.en.html) only read the log. On a trusted management network, set `BMC` to your controller's host name and `IPMI_USER` to an existing account with permission to read the SEL. The `-a` option prompts for the password.

```sh
ipmitool -I lanplus -C 17 -L USER -H "$BMC" -U "$IPMI_USER" -a sel info
ipmitool -I lanplus -C 17 -L USER -H "$BMC" -U "$IPMI_USER" -a sel list last 20
```

The first command shows allocation fields if supported. The second lists up to 20 recent events. For a full record, export the SEL from MegaRAC or omit `last 20`. Keep the export private. Save it before a busy test can overwrite older events.

**If the commands fail**, first confirm that the client can reach the correct management interface and that the account is allowed to read the SEL. If your controller uses another approved cipher suite, check the board documentation. On the host, a working local KCS interface also permits `ipmitool -I open sel info` and `ipmitool -I open sel list last 20`. If both paths fail, keep the last good export and flag a gap. Never interpret a failed read as an empty log.

## Calculate SEL usage

On 14 December I checked the allocation three times. Each time I got these values.

| Field in `sel info` | My reading | How I checked it |
| --- | ---: | --- |
| `# of Alloc Units` | 1,022 | Total units in the log |
| `# Free Units` | 1,009 | 1,022 − 1,009 = 13 units in use |
| `Alloc Unit Size` | 18 bytes | 1,009 × 18 = 18,162 bytes free |
| `Max Record Size` | 1 unit | Each record fits in one unit |
| `Entries` | 13 | Matches the occupied units |
| `Free Space` | 18,162 bytes | Matches the free units × unit size |

**Use the allocation fields for the percentage.** On this controller the calculation is

```text
used_pct = 100 × (total_units − free_units) / total_units
         = 100 × (1022 − 1009) / 1022
         = 1.27%
```

The [ipmitool implementation I checked](https://github.com/ipmitool/ipmitool/blob/master/lib/ipmi_sel.c#L1487-L1558) uses 16 bytes per entry for its headline `Percent Used`. Here the BMC allocates 18. At 818 occupied units the allocation formula gives **80.04%** and the 16-byte calculation displays **78%**. That's a calculated example of how a warning could arrive late.

To fix the graph, I kept the Redfish count as a separate series and fed the allocation percentage to the SEL gauge in Zabbix.

1. Read the total, free units, unit size and maximum record size together. Use your controller's values. If the fields are missing, the total is zero or the free count exceeds the total, mark the sample unavailable.
2. On this one-unit-per-record layout, cross-check the entry count and free bytes as above. If they disagree, read again. An event may have arrived between requests. Discard a sample that still fails the checks.
3. Compare the gauge with an independent `sel info` reading. I got **1.27%** in three consecutive one-minute samples. My warning started at 80%. I raised the priority at 95% or on overflow and tracked five minutes without a valid sample separately.

I checked the thresholds offline for all 1,023 possible counts from 0 through 1,022. I verified the gauge and trigger logic. Delivery of notifications was outside this test.

### When the log fills up

1. Save a full export and the current allocation fields. A busy circular log can overwrite the oldest evidence even while the count stays unchanged.
2. Compare the newest native record with the previous export. Track the event type, boot interval and whether it is still repeating. For new ECC records, [investigate the memory](../memory-ecc/README.md#two-counters-to-watch) before considering any cleanup.
3. Keep the two sources separate. For **space remaining**, use validated free units. For **new events**, compare the records. The Redfish count of 10 and the native count of 13 were different views on my board.
4. After correcting the cause, check several fresh samples for recurrence. Occupancy can stay high even after the fault stops. Don't clear the SEL to make the gauge green. If your retention policy requires a clear, archive and verify the export first and establish a new baseline afterwards.

## Is this a new error?

During the [memory test](../memory-ecc/README.md#what-changed), I saw an ECC event with these two times in the same Redfish record.

| [Redfish LogEntry field](https://redfish.dmtf.org/schemas/v1/LogEntry.v1_15_0.json) | Time on 15 December | Meaning |
| --- | --- | --- |
| `EventTimestamp` | 17:33:21 | When the event occurred |
| `Created` | 19:11:37 | When the log entry was created |

The displayed times differ by **1 hour 38 minutes 16 seconds**. I couldn't measure the network delay from these fields. A rule using only `Created` could have blamed the later 2133 MT/s run for an earlier error.

- Before starting a test, note the last native SEL record ID and the boot event. Check the clock and time zone on both sides. One of my clients displayed an hour's offset.
- Compare new IPMI records with the earlier snapshot. For a Redfish alert, check the event time, message and boot interval. I don't assume the two interfaces use identical IDs.
- If the clock jumps, follow the [boot sequence in the SEL](../first-boot/README.md#read-the-records-in-sequence). If the log was cleared or your reference record disappeared, start a fresh baseline and flag the gap.

My full log stayed at **1,022 entries** while new ECC records arrived. MegaRAC showed `Circular`, Redfish showed `WrapsWhenFull`, and F09 showed `Do Nothing` for a full SEL. I watched the newest records as well as the fill level.

For the alert rule, I would retain both timestamps, normalise them to UTC and correlate the message with the native record in that boot. A record created today for an earlier event belongs to that earlier incident. If the event time is missing or the clock changed, leave attribution uncertain and check the next fresh sample. Don't discard an uncorrectable ECC warning because its timestamp looks old.

## When the slot looks wrong

Redfish once labelled an ECC event `DIMM_P0_A0` even though A0 was empty. After I moved the DIMM to A1, the inventory still showed B1 at the previous speed. I compared the physical slot, active BIOS settings and MemTest86 screen after POST. If those disagree, I record the discrepancy and repeat with a single DIMM in a documented slot before blaming a socket.

1. Save the original event, inventory and last record ID. Note the slot printed on the board, module model and test speed. Shut down and disconnect all power before physical inspection.
2. With one compatible DIMM in a documented slot, compare the next POST and test screen with the new inventory. Check for a **new** event from the current boot. If the inventory still describes the previous installation, mark that field stale.
3. If an event recurs, use the [one-variable comparison](../memory-ecc/README.md#isolate-a-module-or-slot). When a label disagrees with a known physical position, keep both observations in the incident record. I have no reliable translation from A0 to B1 and would not replace a part on that label alone.

## When a reading disappears

| Symptom | First check | How I judge the result |
| --- | --- | --- |
| Rear fan spins, graph is blank | Compare the name and sensor number in IPMI and Redfish after POST. | My filter watched 160. The [working sensor was 185](../fan-control/README.md#monitoring). I checked for fresh RPM samples after switching the filter. |
| A temperature vanishes with the host off | Check host power and the sensor state. | I saw `Absent` for memory and board sensors. I leave a gap and check again after POST. |
| Redfish times out | Check TCP connectivity, certificate trust and the host name first. Then repeat the same read on its own. | With HTTPS verified, the same log request took 11.401 s during a burst and 1.154 s outside it. |

### A sensor is absent with the host off

Check host power first. If the host is intentionally off, leave the sample unavailable. Wait for the next normal POST, then compare the fresh Redfish state and local IPMI reading with their last working values. If the sensor is still missing, check whether it exists in the SDR list and whether only that channel is affected. For fans use the [sensor map decision table](../fan-control/README.md#1-identify-the-sensor). Treat lost temperature visibility on a running host as a monitoring fault.

### A request times out

1. Use the same management client, trusted certificate chain and controller name as the collector. Check DNS, HTTPS and the actual status. A certificate error needs a trust or name correction. An authentication or permission error needs an account check. Neither is evidence for restarting the controller.
2. Try one read of the Redfish service root (`GET /redfish/v1/`) and then the affected resource, separately. Check another known-good client if available. Compare the BMC web page, local IPMI and Redfish. A responsive login page does not guarantee a responsive Redfish service.
3. If a standalone read works, space out the monitoring requests and compare several polling cycles with the same timeout. If readings stabilise, retain the spacing and keep watching for gaps. My two timings suggest a useful test. They don't establish the cause.
4. If only one resource fails, follow the link advertised by that controller and compare permissions and host state. If IPMI is working, keep using it to watch cooling while diagnosing Redfish. If several Redfish resources repeatedly fail on independent clients, follow the [persistent outage checks](#when-redfish-stayed-unresponsive).

### When Redfish stayed unresponsive

On 15 December, HTTPS still returned the web page, but the service root failed to return data in 72 seconds. I confirmed the problem from a second computer. This was a separate incident from the slow request above.

> [!WARNING]
> The following is a **management controller restart**. It interrupts remote management, KVM and sensor polling. Never do this during a firmware or configuration update, with active virtual media, or when remote management is your only recovery path. Check the impact on cooling and arrange local access first.

During an agreed maintenance window I checked the board identity, host health and media use. I saved the last good readings and noted the host boot ID privately. With local IPMI working, I ran this [BMC command](https://manpages.debian.org/bookworm/ipmitool/ipmitool.1.en.html) once on the Linux host with administrative privileges.

```sh
ipmitool -I open mc reset cold
```

- **Verify recovery.** Wait for the BMC to initialise. Check local IPMI, HTTPS identity, the service root and the original failing sensors. Verify the host boot ID, applications and cooling. The host on my board stayed up. I still saw a later timeout, so I checked ten more minutes of fresh readings. CPU temperature, fan speed, power state and SEL usage each returned ten of ten expected samples.
- **If it fails again**, use the local console, confirm cooling and preserve the timestamps, resource names and response codes. Stop before a second reset. Ask the supplier to review the incident. Restoring sensor reads does not establish that the alert delivery path works.

---

[← 06 · BIOS F09 and firmware limits](../bios-f09/README.md) · [Handbook](../../README.md)
