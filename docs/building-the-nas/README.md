[← Handbook](../../README.md) · [Find your symptom](../../README.md#find-your-symptom)

# 01 · Building the NAS

I built my NAS around a **Gigabyte MJ11-EC1-OT** in a **4U R-CASE 6**. The Mini-ITX board takes up just one corner. These three views show how I fitted the hard drives, CPU cooler and a second NVMe adapter around it.

[Front panel](#the-front-panel) · [Inside the case](#inside-the-case) · [The second NVMe](#the-second-nvme) · [Detection tests](#what-the-led-told-me)

## The front panel

![Three 120 mm fans behind the front grilles. Four separate metal plates sit above them, each with an SSD cutout.](nas-front.jpg)

*Three front fans, four mounting plates. The seam between the middle two plates sits above the centre fan.*

Each plate marked `SSD` sits on top of a drive cage. I mounted the 3.5-inch hard drives vertically underneath. To see how they fit behind the fans, [look at the case from the side](#the-second-nvme).

## Inside the case

![View from above with the rear fan at the upper left, the CPU fan on its heatsink, the power supply behind it and the drive cages to the right.](nas-layout.jpg)

*The rear of the case is on the left. The four plates from the first photo run down the right-hand side.*

I replaced the stock fan on the **AMD EPYC Embedded 3151** with the small Noctua you can see on the aluminium heatsink. The larger Noctua at the back is the 80 mm fan I measured in [Chapter 02](../fan-control/README.md#1-identify-the-sensor). The three 120 mm fans at the front were outside that test.

| Location | Hardware in my build |
| --- | --- |
| Chassis | R-CASE 6 · 4U |
| Motherboard | Gigabyte MJ11-EC1-OT · Mini-ITX |
| Processor | AMD EPYC Embedded 3151 |
| CPU fan | Noctua NF-A6x25 PWM · 60 mm |
| Rear panel | Noctua NF-A8 PWM · 80 mm |
| Front panel | 3 × Noctua NF-A12x25 FLX · 120 mm |
| Onboard M.2 | KIOXIA EXCERIA PLUS G3 · 1 TB |

## The second NVMe

![Side view with the onboard M.2 drive below the CPU cooler, an upright AXAGON card in the middle and the edges of the hard drives on the right.](nas-side.jpg)

*The two SSDs are easiest to spot from here. One lies flat on the blue board. The other stands upright between the board and the hard drives.*

The KIOXIA lies just below the CPU cooler. For the second drive, I connected the board's `U2_2` port (SlimSAS 8i) to a C-Payne riser. The upright card in the riser is an AXAGON PCEM2-N. The photo shows how the parts fit. I checked detection separately.

### What the LED told me

On 20 December 2026 I tried the same AXAGON card and Samsung 980 (500 GB) in two computers. The LED lit up in both.

| Connection | What the computer detected |
| --- | --- |
| AXAGON in another computer's PCIe slot | The Samsung 980 appeared as an NVMe drive. |
| AXAGON via the C-Payne riser on the MJ11 | Only the onboard KIOXIA appeared. The Samsung controller (`144d:a809`) was missing from `lspci`. |

That sent me back to the PCIe connection. A lit LED alone couldn't tell me whether the computer had found the controller.

I also tried the BIOS F09 setting `Force to 5.0 GT/s` and restored `Auto` afterwards. The Samsung was still missing. The link readings I could check didn't change, so I couldn't establish whether the setting had taken effect on `U2_2`.

> [!NOTE]
> **Open question**  
> I haven't isolated the cause. The comparison changed the computer and the connection path together. It can't tell me whether the cable, riser or board is responsible.

**Start with the controller list.** If your layout looks like mine, identify the onboard SSD first. Then run the [three Linux checks](../second-nvme/README.md#check-for-the-controller-first) before moving anything.

- **One controller, the onboard drive.** Trace [the cable, power and riser](../second-nvme/README.md#which-connector) with power disconnected. Retest after changing one item at a time.
- **Two controllers, one disk.** Leave the cable in place and [check the driver and namespaces](../second-nvme/README.md#when-pci-sees-the-controller-but-linux-shows-no-disk).
- **Two disks.** Match both models and capacities to the hardware you installed. A new device name on its own can be misleading.

## From the case to the sensors

The rear fan in the [overhead photo](#inside-the-case) gave me the opposite puzzle. I could see it working, yet the management controller had no speed reading. The next chapter follows that fan from the header to the monitoring graph.

---

*I took all three photos, cropped them and covered identifying labels. The handbook cover is an AI illustration based on the front view.*

[← Handbook](../../README.md) · [Next · 02 · Fan monitoring and control →](../fan-control/README.md)
