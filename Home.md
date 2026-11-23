# Tuxchange wiki

> [!IMPORTANT]  
> It is recommended to use [ctrpass](https://github.com/finthetechguy/ctrpass) instead.
> It is my new Rust-based library + Linux CLI + GUI, which doesn't rely on `systemd` and Python.
> ctrpass is also more user-friendly and provides a library for the potential of porting to other hardware.

> [!WARNING]  
> This wiki is **not** finished, information may be outdated or missing.

## Getting started

1. [Hardware](Hardware): which Wi-Fi chipset and operating system you need. Read this first,
   because it is the biggest blocker..
2. [Getting your keys](Getting-your-keys): data you supply from your own 3DS.
3. [Installation](Installation): packages, the installer, the service.
4. [First StreetPass](First-StreetPass): what a successful exchange looks like

## Usage

- [CLI reference](CLI-reference): every command and flag.
- [GUI guide](GUI-guide): what each control does.
- [Systemd operation](Systemd-operation): running it unattended, the watchdog, the logs.
- [The MAC filter](The-MAC-filter): why a console will only exchange once, and the two
  ways around it.

## Troubleshooting guides

- [Troubleshooting](Troubleshooting): reading the verdict block, and failures that look like bugs
  but are not.
- [Running the self-tests](Running-the-self-tests): including how to point them at your own
  captures.

## Understanding it

- [Protocol overview](Protocol-overview): a sketch of what happens on the air.