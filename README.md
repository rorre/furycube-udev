# FURYCUBE Keyboard udev Rules

![](https://driver.furycube.com/images/start_bk_dark.svg)

This is the udev rules that can be installed in order to configure the keyboard on [Furycube's driver website](https://driver.furycube.com)

## Supported Keyboards

- FURYCUBE M30HE
- FURYCUBE M68HE

Vendor ID and Product ID used in this script is generated from FURYCUBE's driver page source code

## Installation

1. Copy the rule file to `/etc/udev/rules.d`
2. Reload and retrigger the rules (as root)

```
udevadm control --reload-rules
udevadm trigger
```
