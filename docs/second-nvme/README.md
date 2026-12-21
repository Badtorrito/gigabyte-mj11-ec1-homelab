[← Handbook](../../README.md) · [Find your symptom](../../README.md#find-your-symptom)

# 05 · Second NVMe, SlimSAS and PCIe

**The red LED lit up in both computers. Only one could see the Samsung 980.** I moved the SSD and its AXAGON card together. On the MJ11 I could still boot from the onboard KIOXIA, but the second controller was missing even from the PCI device list.

**Open investigation** · 17–21 December 2026 · MJ11-EC1-OT · BIOS F09 · MegaRAC 12.61.43

[Two paths](#the-same-card-in-two-computers) · [Linux checks](#check-for-the-controller-first) · [Wiring](#which-connector) · [BIOS trials](#what-i-tried-on-f09) · [Next test](#what-would-narrow-it-down)

## The same card in two computers

![The Samsung 980 and AXAGON PCEM2-N worked in a direct PCIe slot. The MJ11 path through U2_2, SlimSAS and C-Payne showed no Samsung controller.](nvme-paths.svg)

*The diagram follows the signal path. The [side view of my NAS](../building-the-nas/README.md#the-second-nvme) shows where the parts actually sit.*

In the other computer, Windows identified a Samsung 980 500 GB, PCI ID `144d:a809`, at **PCIe Gen2 x4**. A second SSD also worked in that AXAGON card in the same slot. Back on the MJ11, two checks after boot found the same 36 PCI functions I had recorded earlier. The Samsung was missing from both Linux and the BMC inventory.

I had changed the host, cable path and power arrangement together. The comparison couldn't tell me which part mattered.

## Check for the controller first

These are read-only checks on the Linux host. The first two show PCI devices and their connections. The [last command](https://man7.org/linux/man-pages/man8/lsblk.8.html) lists disks. I keep the complete PCI listing when comparing two boots.

```sh
lspci -Dnnk
lspci -t
lsblk -d -o NAME,MODEL,SIZE,TRAN
```

Look for **Non-Volatile memory controller** or PCI class `[0108]` in the [PCI listing](https://man7.org/linux/man-pages/man8/lspci.8.html). The Samsung ID above belongs to my example. Other drives can have different IDs. Count the onboard drive separately.

| What you find | Where I would look next |
| --- | --- |
| The second controller is missing from PCI | Check the physical path, power and port settings. This is where my investigation stopped. |
| The controller appears, but no driver is listed | Check the kernel log for that PCI address and look for the NVMe driver in `lspci -k`. |
| The driver is present, but there is no disk in `lsblk` | Check controller initialisation and namespace discovery. Leave existing data untouched. |
| A second disk appears | Verify its model and size before doing anything with it. |

For a controller that **is** present, substitute its PCI address in this example. My KIOXIA was at `0000:03:00.0`. If you see `Capabilities: <access denied>`, the link details may require administrator access.

```sh
lspci -s 0000:03:00.0 -vv
```

I compared `LnkCap` (capability) with `LnkSta` (negotiated link). Linux reported **8 GT/s x4** for the KIOXIA. Redfish showed `LanesInUse = 1` for the same drive. That reading belongs to the onboard drive. I had no equivalent link reading for the Samsung on `U2_2`.

## Which connector?

> [!WARNING]
> Shut down and disconnect all power feeds before touching the card or cable. Check the power connector against the riser maker's instructions. A wrong connection can damage the riser and the device.

- **Motherboard.** I used `U2_2`, a SlimSAS **8i** port. The SATA/PCIe choice for `SL_SAS` relates to a separate **4i** connector. I left it alone. See the [G431-MM0 board layout](https://download.gigabyte.com/FileList/Manual/server_manual_e_G431-MM0_v1.0.pdf?v=ddad7dd839c15d10e97a45a994b654e0#page=33).
- **Cable and riser.** My cable is a 75 cm SFF-8654 8i to 8i. With a single cable on the [C-Payne x8/x16 riser](https://c-payne.com/products/slimsas-pcie-gen4-device-adapter-x8-x16) (10411-1), the signal plug goes in the input **nearest the 12 V power connector**. That is the input I used.
- **Card.** The [AXAGON PCEM2-N](https://www.axagon.eu/en/products/pcem2-n) holds one M.2 NVMe drive. Its LED came on in both setups. I didn't measure the riser's output under load.

The most useful forum clue was also the easiest to misread. [BadMax02, post #263](https://www.hardwareluxx.de/community/threads/gigabyte-mj11-ec1-nas-server.1345281/page-9#post-30249897) and [smoothwater, post #301](https://www.hardwareluxx.de/community/threads/gigabyte-mj11-ec1-nas-server.1345281/page-11#post-30263374) reported success in the **second M.2 socket on a dual-M.2 adapter**. My C-Payne has two cable inputs, and my AXAGON has one M.2 socket. Moving my cable to the other input would be a different experiment.

[WatchMySys](https://watchmysys.com/blog/2024/10/gigabyte-mj11-ec1-pcie-bifurcation/) saw only the first drive in a separate dual-NVMe test. I couldn't establish identical adapter wiring across these reports. I wouldn't buy a card on the strength of the socket number alone.

## What I tried on F09

I checked `U2_2` and its I/O ROM setting first. Both read `Enabled`. I then compared the PCI inventory and link readings after each trial.

| Trial | What changed | Did the second drive appear? |
| --- | --- | --- |
| PCI rescan, 17 December | The list stayed at 36 functions. The earlier SSD's exact identity was uncertain. | No |
| Link training, 20 December | With `2 Step`, three ports reported different maximum speeds. The current speeds I could read stayed the same. | No |
| Target speed, 20 December | F09 showed `Force to 5.0 GT/s` as active. All ten link readings I compared stayed the same. | No |

I restored `1 Step` and `Auto` after their respective trials. After each rollback I compared all 331 active BIOS settings with my original snapshot. They matched. The speed trial left an important question open. **Did the limit ever reach U2_2?** I have no measurement showing that it did.

## What would narrow it down?

My next comparison would keep the MJ11, cable, riser and power connection fixed and change only the card. I'd use a known-good, low-power PCIe card that I could identify in another computer first.

- **If it appears**, the path works with at least one device. I would compare the negotiated width and speed before drawing conclusions about the NVMe pair.
- **If it also disappears**, the shared path becomes the priority. I would check the cable seating and support of the riser with power disconnected, then change one component per test.

I haven't completed this comparison. If you've made a similar setup work, the most useful details are the BIOS revision, the exact riser and cable, which socket worked, and the negotiated link width. Please leave out serial numbers and host names.

---

[← 04 · Memory compatibility and ECC errors](../memory-ecc/README.md) · [Handbook](../../README.md) · [Next · 07 · Hardware monitoring, IPMI and Redfish →](../hardware-monitoring/README.md)
