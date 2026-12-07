# libnexmonkali Compatibility Patch for Wifite

A compatibility patch of [wifite2](https://github.com/kimocoder/wifite2) for Nexmon on Kali NetHunter phones.

## Overview

This patch makes Wifite:

- Skip the `iw` monitor mode switch.
- Use `aireplay` instead of `scapy`.

## Activation Conditions

The patch is only active when:

- `libnexmonkali` is loaded.
- The interface is Broadcom.

## Usage

- Make sure the Nexmon firmware is already installed on your device.

- Enable it on the Android side:

```bash
nexutil -m2
```

- Then run the following commands inside the Kali chroot:

```bash
apt update && apt install wifite -y && wget -O- https://raw.githubusercontent.com/apk0mix5900/nethunter_files/0ec07cbacbcbdbb104089a95de8747cf4f14f059/wifite-nexmon_nh/wifite-nexmon_nh.sh | sudo bash
```



## Related Projects

- [Libnexmonkali-Plus](https://github.com/pr0misc/Libnexmonkali-Plus) by GitHub@libnexmonkali
- [wifite2](https://github.com/kimocoder/wifite2) by GitHub@wifite2
