# Gigabyte MJ11-EC1 homelab

I use a Gigabyte MJ11-EC1-OT with an AMD EPYC Embedded 3151 as a home NAS. These notes document the hardware problems I ran into, the community advice that helped, and what I could verify on my board.

## 01 · [Getting SYS_FAN1 readings and fan control](docs/fan-control/README.md)

**BIOS F09 · BMC 12.61.43 · G431-MM0-OT · Tested 16 December 2026**

The rear fan was spinning, but IPMI showed `No Reading`. One underscore turned out to matter. The controller’s `SYS_FAN_1` (0xA0) points to a backplane controller. The onboard header uses `SYS_FAN1` (0xB9).

My first attempt restored the rear RPM reading and drove the CPU fan to 3000 RPM at idle. The [test report](docs/fan-control/README.md#first-test) explains why I rolled that change back, how I paired the tachometer inputs with PWM outputs, and how I checked which temperature rule controlled the rear fan.

[Channel map](docs/fan-control/README.md#channel-map) · [Fan curves](docs/fan-control/README.md#temperature-rules) · [333 Redfish readings](docs/fan-control/measurements.csv)

![The rear fan settled at 750 RPM, reached 1500 RPM when I changed the motherboard rule and returned to 750 RPM when I restored it.](docs/fan-control/fan-response.svg)

> **Before trying a change**, read the [test limits](docs/fan-control/README.md#limits). The measurements cover one board and one rear fan at low load. An incorrect BMC map can affect CPU cooling.

## Acknowledgements

Thank you to [Gizmo_Ger on Hardwareluxx](https://www.hardwareluxx.de/community/threads/gigabyte-mj11-ec1-nas-server.1345281/page-61#post-31229844) for the clue about the product identity and for [documenting the earlier work](https://github.com/Gizmo-Ger/sys-fan-mj11-g431mm0). The [chapter credits](docs/fan-control/README.md#thanks-and-follow-up) also link to work by PeterF and Oliver Obenland.
