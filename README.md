![MJ11-EC1 · My homelab handbook. Four drive plates above three front fans.](assets/mj11-banner.png)

# Gigabyte MJ11-EC1 homelab

**MJ11-EC1-OT** · AMD EPYC Embedded 3151 · BIOS F09 · BMC 12.61.43

When I put this NAS together, I could see the rear fan spinning, but the board reported no speed. The second NVMe adapter lit up, yet Linux couldn't see the drive. I wrote down what I could verify on my board so the next owner can start with the clues that helped me.

[Find your symptom](#find-your-symptom) · [Community credits](#acknowledgements)

## [01 · Building the NAS](docs/building-the-nas/README.md)

Three views inside my 4U R-CASE 6. The onboard KIOXIA worked. **The second NVMe is still an open question.** I tested the same card and drive in another computer.

[Front panel](docs/building-the-nas/README.md#the-front-panel) · [Parts and layout](docs/building-the-nas/README.md#inside-the-case) · [Second NVMe tests](docs/building-the-nas/README.md#the-second-nvme)

<a name="01--getting-sys_fan1-readings-and-fan-control"></a>

## [02 · Fan monitoring and control](docs/fan-control/README.md)

**I verified rear fan control at low load.** The onboard sensor is `SYS_FAN1` (185). My first map also drove the CPU fan to 3000 RPM at idle. Read the [test limits](docs/fan-control/README.md#limits) before trying a change.

[Channel map](docs/fan-control/README.md#channel-map) · [Fan curves](docs/fan-control/README.md#the-two-rules-i-kept) · [Response chart](docs/fan-control/README.md#measured-response) · [333 Redfish samples](docs/fan-control/measurements.csv)

## Find your symptom

| What you see | Start here |
| --- | --- |
| The NVMe adapter lights up but the drive is missing | [Compare both computers](docs/building-the-nas/README.md#what-the-led-told-me) |
| The rear fan spins but IPMI shows `No Reading` | [Check the sensor name](docs/fan-control/README.md#1-identify-the-sensor) |
| The CPU fan reaches 3000 RPM after a map change | [Failed test and rollback](docs/fan-control/README.md#first-test) |
| The monitoring graph is blank | [Check the sensor ID](docs/fan-control/README.md#monitoring) |
| The fan stays fast after restoring a profile | [Compare the two trials](docs/fan-control/README.md#temperature-rules) |

## Acknowledgements

Thank you, [Gizmo_Ger](https://www.hardwareluxx.de/community/threads/gigabyte-mj11-ec1-nas-server.1345281/page-61#post-31229844). Your comment about the product name gave me a place to start. Seeing `G431-MM0-OT` next to `MJ11-EC1-OT` finally made me wonder which fan map my controller was using.

[Earlier work and an open question about SYS_FAN2](docs/fan-control/README.md#thanks-and-follow-up)
